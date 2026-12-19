# Subscription

RevenueCat を使ったサブスクリプションとアプリ内課金を、小さな async API で扱う。

![Swift](https://img.shields.io/badge/Swift-6.0-orange.svg)
![Platforms](https://img.shields.io/badge/Platforms-iOS%2017.0%2B%20%7C%20macOS%2014.0%2B-blue.svg)
![SPM](https://img.shields.io/badge/SPM-compatible-green.svg)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

[English](./README.md) | 日本語

## 概要

アプリが触るのはストアの型ではなく `SubscriptionUseCase` ひとつ。ペイウォールに必要な
4 つ — 権利の確認、商品の一覧、購入、更新や失効の反映 — をまとめて引き受ける。

- 権利が起動をまたいで残る。圏外のコールドローンチで、払っている人が無料に落ちない
- 端末が知っている読みとサーバー確認を、意図的に別の API として分ける。
  どちらの答えかは値そのものが持つ（規約ではなく型で分かる）
- 購入・復元・ユーザー同期
- 権利の変化を流す `AsyncStream`（アプリが起こしていない変化も届く）
- RevenueCat Paywalls で作ったペイウォールは別プロダクト `SubscriptionRevenueCatUI`。
  自前のペイウォールとの切り替えを一か所で行える
- ペイウォールの骨格は別プロダクト `SubscriptionUI`。請求される実額が常に主表示
- 全体が Sendable。状態は actor が持つ

## 使い方

```swift
import Subscription

let useCase = SubscriptionUseCaseImpl(
    configuration: SubscriptionConfiguration(apiKey: apiKey, entitlementId: "premium"),
    entitlementCache: FileEntitlementCache(url: entitlementFileURL)
)

if try await useCase.checkSubscriptionStatus().isActive {
    unlockPremium()
}
```

`checkSubscriptionStatus()` はストアに問い合わせる。アクセスの可否を決めるならこちらを使う。
`getSubscriptionStatus()` は即座に返る読みで、端末がすでに知っていることを答える。

その「知っていること」はプロセスより長く生きる。ストアが確認できた読みは渡した
`EntitlementCache` に書かれ、ストアに届かない起動は「未加入」からではなくそこから始まる。
期限を過ぎても `gracePeriod` の間は有効で、答えは `.lastKnown(at:)` として返るので、
今ストアが答えたものと区別できる。

```swift
switch status.verification {
case .confirmed:            break   // この起動でストアが答えた
case .lastKnown(let date):  break   // date にストアが言ったことで走っている
case .unverified:           break   // まだ何も分かっていない。「未加入」ではない
}
```

キャッシュに既定値は無い。置き場所はアプリのものだから —— ファイル、App Group の
`UserDefaults`、キーチェーン。`InMemoryEntitlementCache` は降りるための実装で、
その代償は最初の箇条書きのとおり。

## ペイウォール

`SubscriptionUI` は別プロダクト。どのアプリでも同じになる部分だけを持つ。
デザインシステムに依存せず、色・書体・背景は選ばない。

```swift
import SubscriptionUI

PaywallView(
    pages: [PaywallPage(id: "unlock") { UnlockArtwork() }],
    links: PaywallLegalLinks(terms: termsURL, privacy: privacyURL),
    onEntitled: { dismiss() }
)
```

現在のオファリングを読み、年額を先頭に置いて選択済みにし、渡されたページをめくり、
復元ボタンと 2 本の法的リンクを持つ。**請求される実額が各行で最も大きい文字**で、
それを変える引数は無い —— 審査 3.1.2(c) を規約ではなく構造で守る。

- 無料トライアルは、トライアルを使える人にだけプランの下に小さく出す（`SubscriptionPackage.introductoryOffer`。
  期間・対象かどうか・通常の額を最初に請求する日は `IntroductoryOffer` が持つ）
- `offering:` に ID を渡すと current でなくその offering を売る（`SubscriptionUseCase.loadOffering(id:)`・
  `purchase(packageId:inOffering:)`）
- `onPending` は承認待ち（Ask to Buy）、`onNothingToRestore` は復元するものが無かったときに呼ばれる
- 日本語の文言は `labels: .japanese`
- ウィジェットなど use case の無いプロセスは、同じ `EntitlementCache` を読んで
  `CachedEntitlement.lastKnownStatus(gracePeriod:at:)` でアプリと同じ判定をする

### RevenueCat のペイウォールに切り替える

RevenueCatUI に依存するのは `SubscriptionRevenueCatUI` だけ。RevenueCat のダッシュボードで
作ったペイウォールを出し、`PaywallContainer` が `PaywallMode` に従って自前のペイウォールと
どちらを出すかを決める。

| `PaywallMode` | 出るもの |
|---|---|
| `.custom` | 常に自前。RevenueCat には何も問い合わせない |
| `.revenueCat(offering:)` | その offering の RevenueCat ペイウォール（`nil` なら current） |
| `.automatic(offering:)` | offering にダッシュボードでペイウォールが付いていれば RevenueCat、無ければ自前 |
| `.revenueCat(placement:)` / `.automatic(placement:)` | 同じ規則で、ダッシュボードが placement に配る offering を使う |

RevenueCat のペイウォールを出せない理由があるとき —— 環境に `SubscriptionUseCase` が無い、
SDK が設定されていない、offering の読み込みに失敗した、指定した offering が無い —— は
自前のペイウォールを出す。

```swift
import SubscriptionRevenueCatUI
import SubscriptionUI

PaywallContainer(
    mode: .automatic,
    onEntitled: { analytics.track(.purchaseCompleted) }
) { handlers in
    NavigationStack {
        PaywallView(
            pages: pages,
            links: links,
            offering: handlers.offeringIdentifier,
            onEntitled: handlers.onEntitled,
            onError: handlers.onError,
            onPending: handlers.onPending,
            onNothingToRestore: handlers.onNothingToRestore
        )
        .toolbar {
            ToolbarItem(placement: .cancellationAction) {
                Button("閉じる", action: handlers.onDismiss)
            }
        }
    }
}
```

コンテナはどちらのペイウォールにも枠（ナビゲーションバーや閉じるボタン）を付けない。
RevenueCat のペイウォールは閉じるボタンを自分で描くので、ナビゲーションバーと閉じるボタンは
`custom` のクロージャの中に入れ、コンテナ自体はそのままシートに載せる。
`onEntitled` / `onError` / `onDismiss` / `onPending` / `onNothingToRestore` はどちらのペイウォールでも
呼ばれる。自前のほうにはクロージャに渡る `PaywallHandlers` として届く。`handlers.offeringIdentifier` を
`PaywallView` に渡すと、自前に落ちたときも mode が指した offering を売る。

`PaywallMode` と、それをどちらを出すかに変える規則（`PaywallMode.choice(for:)`）は
`SubscriptionUI` にある。RevenueCatUI をリンクしないアプリでも設定値として持てる。

#### カスタム変数と、買えた商品

ダッシュボードのペイウォールは、文の `{{ custom.名前 }}` にアプリの値を差し込む。値は
`PaywallVariable` で渡し、買えた後は `SubscriptionStatus` を受け取る。

```swift
PaywallContainer(
    mode: .automatic,
    variables: ["headline": .string(headline), "trial_charge_date": .string("9/17")],
    onEntitled: { status in
        if status.activePackageId == "pro.yearly" { askForNotifications() }
    }
) { handlers in … }
```

`status.activePackageId` は App Store の商品 ID。`SubscriptionPackage.productId` も同じ ID で、
ダッシュボードでのパッケージの名前によらない。`RevenueCatPaywallView` には、祖先に
`.paywallVariables(_:)` を付けて渡す。

### 自前のペイウォールの表示を数える

RevenueCat は自分のペイウォールの表示は自分で数えるが、アプリが描いたペイウォールは、出したと伝える
まで Paywall Encounter のチャートに載らない。表示ごとに 1 回、画面に出たところで
`trackPaywallImpression(source:)` を呼ぶ。`source` は出した場所で、RevenueCat のペイウォール ID
として送られ、チャートをこれで分けられる。名前を指定した offering を売るペイウォールは
`offeringId:` も渡す。パッケージで読んだ offering を売るペイウォールは offering そのものを渡す
（`trackPaywallImpression(source:offering:)`）。配られた placement が表示に付く。

```swift
Task { await subscriptionUseCase.trackPaywallImpression(source: "settings") }
```

呼ぶたびに別の表示として数えられるので、同じ表示で `onAppear` が 2 回走っても 1 回にとどめる。
RevenueCat のペイウォール（`RevenueCatPaywallView`）は SDK が数えるので呼ばなくてよい。

### 入口ごとに違う offering を売る

ペイウォールを開く場所を RevenueCat のダッシュボードで placement として名付け、そこに配られた offering
を読む。何も配られていない placement は current の offering を返すので、ダッシュボードを整える前に
出しても壊れない。

```swift
guard let offering = try await subscriptionUseCase.loadOffering(placement: "onboarding") else { return }
offering.servedBy            // .placement("onboarding")。何も配られていなければ .current
offering.metadata["appeal"]  // ダッシュボードの metadata（文字列の値だけ）
try await subscriptionUseCase.purchase(packageId: offering.packages[0].id, from: offering)
await subscriptionUseCase.trackPaywallImpression(source: "onboarding", offering: offering)
```

ID でなく offering そのもので買い、表示を記録すると、placement が RevenueCat に届く。`metadata` は
文字列の値だけを持つ。数・真偽値・オブジェクトの鍵は `droppedMetadataKeys` に入るので、読めない設定を
黙って捨てずに知らせられる。

### オンボーディングの最後にペイウォールを出す

どのアプリもオンボーディングの最後に、閉じられるペイウォールを出す。出すかはオンボーディングを始める前に
1 回だけ決める。`OnboardingPaywallDecision` は、購読中の人・offering の metadata の
`onboarding_paywall` が `off` のとき・価格が無いときに出さない:

```swift
let offering = try? await subscriptionUseCase.loadOffering(placement: OnboardingPaywallDecision.placement)
let status = await subscriptionUseCase.getSubscriptionStatus()
let decision = OnboardingPaywallDecision.decide(offering: offering, status: status)
// .show か .skip(.entitled / .switchedOff / .nothingToSell)
```

`off` 以外の値や値が無いときは出す。ダッシュボードの書き損じで消えない。出すときは、アプリのペイウォールを
`OnboardingPaywallStep`（`SubscriptionUI`）で包む。左上の×とペイウォールの下の「無料のまま続ける」は
いつも型が出し、閉じた・無料のまま続けた・買った・復元したを 1 つの `onFinish` にまとめる:

```swift
OnboardingPaywallStep(
    labels: .japanese,
    onEvent: { event in analytics.send(event.name, event.parameters) },
    onFinish: { exit in router.showHome(askForNotifications: exit.isEntitled) }
) { context in
    MyPaywall(
        offering: offering,
        paywallId: context.paywallId,     // ペイウォール自身が送る paywall_* に付ける pw_id
        onWorking: context.setWorking,    // 購入の間は×と「無料のまま続ける」を押せなくする
        onPurchased: context.purchased,   // 買った SubscriptionPackage を渡す
        onRestored: context.restored
    )
}
```

`onEvent` には `paywall_shown` と `paywall_closed` が届く。どちらも `source=onboarding` と同じ
`pw_id` を持ち、閉じたときは `result`・`via`（`close_button`・`continue_free`、買った・復元したときは
`auto`）・`product`・`open_s` も持つ。名前は共通のイベントのカタログに合わせてある。計測の SDK には
依存しない。×の位置と「無料のまま続ける」を外す引数は無い。

見た目はアプリの物にできる。×・「購入を復元」・「無料のまま続ける」に `ButtonStyle`（`.borderedProminent`
のような PrimitiveButtonStyle も可）を渡す。場所と有無は変わらない。`SubscriptionOnboarding` を import
すれば `PackageDuration` も書ける:

```swift
OnboardingPaywallStep(onFinish: { _ in }) { context in MyPaywall(context) }
    .onboardingPaywallCloseButtonStyle(CircleCloseStyle())   // ラベルは 44pt 四方の xmark
    .onboardingPaywallContinueFreeButtonStyle(.borderedProminent)
```

## ドキュメント

API ドキュメントと Getting Started は `Sources/*/*.docc/` の DocC にある。Xcode の Product › Build Documentation で開ける。

Getting Started に、前提となる App Store Connect / RevenueCat ダッシュボードの設定、
権利の置き場所の選び方、ペイウォールの作り方、シミュレータでは確認できないことを
まとめてある。

## 必要要件

- iOS 17.0+ / macOS 14.0+
- Swift 6.0+
- [RevenueCat SDK](https://github.com/RevenueCat/purchases-ios-spm) 5.90.0+

## インストール

`Package.swift` に追加する。

```swift
dependencies: [
    .package(url: "https://github.com/no-problem-dev/swift-subscription.git", from: "3.0.0")
]
```

Xcode なら `File > Add Package Dependencies...` に
`https://github.com/no-problem-dev/swift-subscription` を指定する。

## ライセンス

[MIT](./LICENSE)
