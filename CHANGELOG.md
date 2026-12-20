# Changelog

All notable changes to this project are recorded in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [3.11.0] - 2026-12-20

### Changed
- RevenueCat comes from `purchases-ios-spm` instead of `purchases-ios`. The appgrowstack SDK
  (swift-app-sdk 0.26.0) depends on `purchases-ios-spm`, and SwiftPM refuses a graph where both
  packages declare the `RevenueCat` target. An app that also names `purchases-ios` directly moves
  to `purchases-ios-spm`; the products (`RevenueCat`, `RevenueCatUI`) keep their names.

## [3.10.1] - 2026-11-15

### Fixed
- `pricePerMonth` and `formattedPrice(_:)` are written in the product's currency. A StoreKit 2
  product carries no storefront locale, so the device locale came back alone and a USD price
  read as won on a Korean-language device ("₩1"). `priceLocale` now carries the product's
  currency code; the customer's digits and separators are kept.

## [3.10.0] - 2026-11-08

### Added
- `SubscriptionCore`, a product holding the values and the port with no RevenueCat:
  `SubscriptionUseCase`, `SubscriptionOffering`, `SubscriptionPackage`, `SubscriptionStatus`,
  `SubscriptionError`, `IntroductoryOffer`, `EntitlementVerification`, `OnboardingPaywallDecision`,
  `SubscriptionConfiguration`, the `EntitlementCache` types and `\.subscriptionUseCase` in the
  environment. An app's presentation layer and its tests can name them without building the SDK.
  `Subscription` re-exports it, so `import Subscription` keeps working; `SubscriptionUseCaseImpl`,
  the RevenueCat implementation, stays there. `SubscriptionCore` re-exports `SubscriptionPlan`.

### Changed
- `SubscriptionUI` depends on `SubscriptionCore` instead of `Subscription`, so it no longer builds
  RevenueCat. A target that uses `SubscriptionUseCaseImpl` next to `SubscriptionUI` has to list
  the `Subscription` product itself, as the apps already do.

## [3.9.0] - 2026-11-08

### Added
- `import SubscriptionOnboarding` is enough to name `PackageDuration`, the type
  `OnboardingPaywallContext.select(_:)` and `purchased(_:)` take, as `import Subscription` already
  is. `SubscriptionOnboarding` re-exports `SubscriptionPlan` with `@_exported`. The rule against
  `@_exported` is about another package's module, whose API would then change with that package's
  releases; `SubscriptionPlan` is a target of this package with no product of its own, so it
  versions with this package and a product has to carry it for an app to reach it.
- `onboardingPaywallCloseButtonStyle(_:)`, `onboardingPaywallRestoreButtonStyle(_:)` and
  `onboardingPaywallContinueFreeButtonStyle(_:)`, taking a `ButtonStyle` or a
  `PrimitiveButtonStyle`, so the ×, "Restore Purchases" and "Continue for free" of
  `OnboardingPaywallStep` can take the app's look, such as a × in a white circle. Only the style:
  where each button is, whether it is shown, its words, its accessibility identifier and when it
  is enabled stay the step's. The ×'s label is the `xmark` symbol in a 44-point square. Without
  them the step draws as before.

## [3.8.0] - 2026-11-08

### Added
- `SubscriptionOnboarding`, a product holding `OnboardingPaywallStep` and its types with no
  RevenueCat, so an app's presentation layer, which does not import RevenueCat, can use the step.
  `SubscriptionUI` re-exports it, so `import SubscriptionUI` keeps working. `PackageDuration` moved
  to a module without RevenueCat for the same reason; `Subscription` re-exports it.
- `OnboardingPaywallContext.purchased(_:)` taking a `PackageDuration`, so a paywall can report a
  purchase by the plan's length. The one taking a `SubscriptionPackage` stays, in `SubscriptionUI`.
- `OnboardingPaywallStep(restore:)`. Given, the step draws "Restore Purchases" at the trailing end
  of the ×'s row, disables the ways out while it runs, and ends with `.restored` when it answers
  `true`. `OnboardingPaywallLabels.restore` (`購入を復元` in `.japanese`).
- `OnboardingPaywallStep(impression:)`. `.byApp` sends no `paywall_shown`, so the app counts the
  impression with its own tracking and `context.paywallId`.
- `OnboardingPaywallContext.select(_:)` and `OnboardingPaywallStep(onClose:)`, which hands an
  `OnboardingPaywallClose`: the `paywall_closed` with `product` set to the plan selected when the
  customer closed without buying. Send it or the `.closed` from `onEvent`, not both.
- `OnboardingPaywallIdentifier`: the fixed accessibility identifiers of the ×
  (`onboarding_paywall.close`), "Restore Purchases" (`onboarding_paywall.restore`) and "Continue
  for free" (`onboarding_paywall.continue_free`), for UI tests.

### Changed
- `OnboardingPaywallEvent.shown` is sent once the paywall has been on screen for a second with the
  app in the foreground, the catalog's impression for `paywall_shown`, instead of the moment it
  appeared. A paywall closed within that second sends no `paywall_shown`. `open_s` still counts
  from the moment it appeared.

### Removed
- The dependency on `swift-docc-plugin`. The documentation is no longer published; Xcode's Build
  Documentation works without it.

## [3.7.0] - 2026-11-08

### Added
- `OnboardingPaywallDecision.decide(offering:status:)` (`Subscription`), which decides whether
  onboarding ends on the paywall: `.skip(.entitled)` for an entitled customer,
  `.skip(.switchedOff)` when the offering's metadata sets `onboarding_paywall` to `off`, and
  `.skip(.nothingToSell)` when there is no offering or it has no packages. Any other value, a
  non-string value or no entry shows it. `placement`, `source` and `metadataKey` name the
  `onboarding` placement, the `onboarding` source and the metadata entry.
- `OnboardingPaywallStep` (`SubscriptionUI`), which wraps the app's own paywall as the last step
  of onboarding. It always draws a × in the top-leading corner and "Continue for free" beneath the
  paywall, has no parameter to move or remove either, cannot be swiped away as a sheet, and ends
  closing, continuing, buying and restoring in one `onFinish(OnboardingPaywallExit)`, once. The
  paywall reports a purchase or a restore through `OnboardingPaywallContext`, which also carries
  `source` and the presentation's `pw_id`.
- `OnboardingPaywallEvent`, the `paywall_shown` and `paywall_closed` the step reports through
  `onEvent`, named as in the shared event catalog (`source=onboarding`, `pw_id`, `result`, `via`
  as `close_button` / `continue_free` / `auto`, `product`, `open_s`). The package still depends on
  no analytics SDK. `OnboardingPaywallLabels` holds the two strings, with `.japanese`.

Nothing existing changes.

## [3.6.1] - 2026-11-01

### Changed
- Corrected the documentation of `syncPurchases()`, which 3.6.0 described as moving purchases
  from the previous identity to the one signed in. It does not: RevenueCat sends a sync as a
  restore only while the current identity is anonymous, so after `syncUser(userId:)` a receipt
  that belongs to another app user identifier stays with it. To bring a purchase over after an
  explicit sign-in that changed the identifier, call `restorePurchases()` when the entitlement is
  not active — never on launch. The behaviour is unchanged.

## [3.6.0] - 2026-11-01

### Added
- `SubscriptionUseCase.syncPurchases()`, which moves the purchases on this device's Apple Account
  to the identity signed in now (`Purchases.syncPurchases`) without any prompt, refreshes the
  cache and returns the resulting `SubscriptionStatus`. `syncUser(userId:)` only swaps the
  identity, so a trial started under the previous identity stayed there after signing in on
  another device until the customer pressed "Restore Purchases". Call it after the `syncUser`
  of an explicit sign-in that changed the user identifier, never on launch: RevenueCat's default
  transfer behaviour would let a throwaway account made after a reinstall take the purchases.
  A rejected sync throws `SubscriptionError.userSyncFailed`. The protocol's default
  implementation answers with `checkSubscriptionStatus()`, so an existing conformance keeps
  compiling; `PreviewSubscriptionUseCase` answers with its status.

## [3.5.0] - 2026-10-28

### Added
- `SubscriptionUseCase.loadOffering(placement:)`, which loads the offering the dashboard serves at a
  placement, and the current offering when it serves none there. `SubscriptionOffering.servedBy`
  (`.placement(_:)`, `.current`, `.identifier`) says which one came back.
- `SubscriptionOffering.metadata`, the offering's dashboard metadata with string values only, and
  `droppedMetadataKeys`, the keys whose values were of another type and were left out.
- `purchase(packageId:from:)` and `trackPaywallImpression(source:offering:)`, which buy from and
  record an impression of an offering the package loaded the way it was found, so a placement's
  offering carries its placement to RevenueCat. If the dashboard has moved the placement to another
  offering since, the package is still bought from the offering that was shown.
- The protocol's default implementations answer `loadOffering(placement:)` with `loadOfferings()`
  and route the two new calls through the identifier-based ones, so an existing conformance keeps
  compiling.

### Changed
- `SubscriptionRevenueCatUI` reads a placement through the same lookup as the core. Its behaviour
  is unchanged: a placement the dashboard serves nothing at still finds no offering there.

## [3.4.0] - 2026-10-27

### Added
- `SubscriptionUseCase.trackPaywallImpression(source:offeringId:)` and
  `trackPaywallImpression(source:)`, which tell RevenueCat that a paywall the app draws itself was
  shown (`Purchases.trackCustomPaywallImpression`), so the Paywall Encounter chart and the
  paywall-view filter of experiment results count it the way they count a RevenueCat paywall.
  `source` is sent as the paywall identifier; the impression carries the offering the paywall
  sells, with its placement and targeting. When that offering cannot be found, or the API key is
  empty, nothing is recorded. The protocol's default implementation records nothing, so an
  existing conformance keeps compiling.

## [3.3.0] - 2026-10-26

### Added
- `SubscriptionPackage.priceAmount` (the price as a `Decimal`) and `priceLocale` (the storefront
  locale the price was formatted in), filled from the store product. They let a paywall do
  arithmetic across packages, such as "save ¥3,600 a year against paying monthly", without
  parsing the formatted `price`. `formattedPrice(_:)` formats such a derived amount in the
  package's own currency and style, and returns `nil` rather than guess a currency when the
  locale is unknown. A new initialiser takes them; the existing initialisers are unchanged and
  leave both `nil`.

## [3.2.0] - 2026-10-08

### Added
- `SubscriptionConfiguration(allowsTestStoreInReleaseBuilds:)`. The RevenueCat SDK crashes on
  purpose when a Test Store key runs in a build compiled without `DEBUG` (TestFlight included).
  Turning this on passes RevenueCat's `forceAllowTestStoreInReleaseBuilds`, for a separate
  development app that is distributed through TestFlight and can never reach the App Store.
  Defaults to `false`, so existing apps behave as before.

## [3.1.1] - 2026-10-01

### Fixed
- `clearUser()` on an identity that is already anonymous (sign-out after a `syncUser(userId:)`
  that failed) used to throw `userSyncFailed`, because RevenueCat refuses `logOut()` for an
  anonymous user, and the entitlement held in memory and in the `EntitlementCache` was left
  behind. It now skips `logOut()` and forgets the entitlement.

## [3.1.0] - 2026-10-01

### Added
- Custom variables for paywalls built in the RevenueCat dashboard. `PaywallVariable`
  (`.string`, `.number`, `.bool`) lives in `SubscriptionUI`, so an app can build the values
  without linking RevenueCatUI. `PaywallContainer(mode:variables:onEntitled:…)` hands them to the
  RevenueCat paywall, and `.paywallVariables(_:)` does the same from any ancestor of a
  `RevenueCatPaywallView`. The app's own paywall does not read them.
- Placements. `PaywallMode.revenueCat(placement:)` and `.automatic(placement:)` look up the
  offering the dashboard serves at a placement (`Offerings.currentOffering(forPlacement:)`), and
  `PaywallMode.placementIdentifier` names it. A placement the dashboard does not know falls back
  to the current offering; a placement set to serve nothing ends at the app's own paywall.
- What was bought. The `onEntitled` of `PaywallContainer(mode:variables:…)` receives the
  `SubscriptionStatus` the purchase or restore left behind; `activePackageId` is the App Store
  product identifier. The existing initialiser and its argument-less `onEntitled` are unchanged.
- `SubscriptionPackage.productId`, the App Store product identifier, and an initialiser that
  takes it. The existing initialiser sets it to `id`.

### Fixed
- A package with a custom identifier in the dashboard (`pro.yearly` rather than `$rc_annual`)
  has the package type `.custom`, and its `duration` used to be `.unknown` and its
  `pricePerMonth` `nil`. Both are now read from the product's subscription period: one year or
  twelve months is `.annual`, one month is `.monthly`.

### Changed
- The minimum RevenueCat SDK is 5.90.0 (was 5.19.0): dashboard paywalls with display rules and
  `offer_price_with_zero` need it. An app pinned below 5.90.0 stops resolving until it raises
  its own requirement.
- `PaywallMode` holds a placement. Two modes that differ only in placement are no longer equal,
  so `PaywallContainer` decides again when the placement changes.

### Compatibility
- Source compatible with 3.0.0: no public symbol was removed or changed, and every addition is a
  new overload or a new property. Code that constructs `SubscriptionPackage` with the existing
  initialiser keeps compiling and gets `productId == id`.
- Behaviour change to check: an app that skipped `.unknown` packages, and whose dashboard uses
  custom package identifiers, now receives those packages as `.annual` / `.monthly`.

## [3.0.0] - 2026-09-30

### Added
- Introductory offers. `SubscriptionPackage.introductoryOffer` is an `IntroductoryOffer`: how it
  is paid (`.freeTrial`, `.payAsYouGo`, `.payUpFront`), one period and how many, the price, and
  whether this customer can take it (`.eligible`, `.ineligible`, `.unknown`). The eligibility is
  asked of the store when the offering loads, and only for packages that have an offer.
  `isEligibleFreeTrial` is the one question a paywall asks before writing "7 days free", and
  `regularBillingDate(from:in:)` is the date the regular price is first charged, counted in
  calendar units. Anything the store did not answer "eligible" is not eligible, so a customer
  who has used the trial is never promised it.
- `PaywallPlanRow` shows a free trial as a caption under the plan title, from the new
  `PaywallLabels.freeTrial`, only when the customer is eligible. The price stays the largest text.
- Choosing an offering by identifier. `SubscriptionUseCase.loadOffering(id:)` and
  `purchase(packageId:inOffering:)`; `PaywallView(offering:)` loads and sells from that offering.
  An identifier the dashboard does not have finds nothing — the current offering is never sold in
  its place. Both calls have default implementations that answer from `loadOfferings()` and
  `purchase(packageId:)`, correct for a conformance that knows a single offering, so existing
  stand-ins compile unchanged.
- `PaywallHandlers.offeringIdentifier`, set by `PaywallContainer` from its mode. Passing it to
  `PaywallView` keeps the fallback to the app's own paywall selling the offering the mode named.
  Until now the fallback always sold the current offering.
- `SubscriptionError.purchasePending`: a purchase waiting for approval (Ask to Buy). Until now it
  arrived as `.purchaseFailed`.
- `onPending` and `onNothingToRestore` on `PaywallView`, `RevenueCatPaywallView`,
  `PaywallContainer` and `PaywallHandlers`. With no `onPending`, a pending purchase goes to
  `onError` as `.purchasePending`, so it is never silent. A restore that finds nothing still does
  not call `onEntitled`.
- `CachedEntitlement.lastKnownStatus(gracePeriod:at:)` is public, so a widget or another
  extension reading the app's `EntitlementCache` applies the same grace rule as the app.
- `PaywallLabels.japanese`, and `PaywallLabels.englishFreeTrial` / `japaneseFreeTrial` for apps
  that assemble their own labels.

### Changed
- **BREAKING.** `SubscriptionError` has a new case, `.purchasePending`. A `switch` over it with no
  `default` stops compiling. `catch` patterns are unaffected.
- **BREAKING.** New parameters, all defaulted, on `SubscriptionPackage.init`, `PaywallLabels.init`,
  `PaywallHandlers.init`, both `PaywallView` initialisers, `RevenueCatPaywallView.init` and
  `PaywallContainer.init`. Call sites keep compiling; the signatures changed.

### Migrating from 2.x
- Raise the requirement to `from: "3.0.0"`. No call site needs to change unless it switches over
  `SubscriptionError` exhaustively; add `.purchasePending` there, as an outcome, not an error.
- A pending purchase used to reach `onError` as `.purchaseFailed`; it now reaches `onPending`, or
  `onError` as `.purchasePending` when there is none.
- To sell the offering a `PaywallContainer` mode names from the app's own paywall too, pass
  `offering: handlers.offeringIdentifier` to `PaywallView`.

## [2.1.0] - 2026-09-27

### Added
- A `SubscriptionRevenueCatUI` product, the only one that links RevenueCatUI. It carries
  `RevenueCatPaywallView`, which shows a paywall designed with RevenueCat Paywalls for an
  offering (the current one for `nil`), and `PaywallContainer`, which shows either that or the
  app's own paywall from one place. After a purchase or a restore the RevenueCat paywall asks the
  `SubscriptionUseCase` whether the customer is entitled, rather than reading the `CustomerInfo`
  RevenueCatUI hands back, so the configured entitlement decides and the `EntitlementCache` is
  refreshed; a restore that finds nothing does not count as entitled.
- `PaywallMode` in `SubscriptionUI`: `.custom`, `.revenueCat(offering:)` and
  `.automatic(offering:)`, with `.revenueCat` and `.automatic` as shorthands for the current
  offering. A struct rather than an enum, because an enum case with an associated value and a
  static property of the same name make `PaywallMode.automatic` ambiguous. `PaywallMode.choice(for:)` is the pure rule that turns the mode and a
  `PaywallOfferingLookup` into a `PaywallChoice`; everything that stops a RevenueCat paywall from
  being shown falls back to the app's own. Held in `SubscriptionUI` so that an app can keep the
  setting without linking RevenueCatUI.
- `PaywallHandlers`: the `onEntitled` / `onError` / `onDismiss` that `PaywallContainer` passes
  to the closure building the app's own paywall, so both paywalls report in the same three
  callbacks.

### Changed
- The minimum RevenueCat SDK is now 5.19.0, the first with `Offering.hasPaywall`.

## [2.0.0] - 2026-09-08

### Added
- The entitlement now survives a launch. `EntitlementCache` is a place the app supplies, every
  reading the store confirms is written to it, and a launch that cannot reach the store starts
  from what is there instead of from "not subscribed". `FileEntitlementCache`,
  `UserDefaultsEntitlementCache` and `InMemoryEntitlementCache` ship with it; there is no
  default, because the place belongs to the app. `UserDefaults.standard` is deliberately not
  one of the answers — an extension reads a different suite, and parallel tests write over each
  other's records.
- `SubscriptionConfiguration.gracePeriod`, three days by default: how long a cached entitlement
  is honoured past its expiration date while the store is unreachable. It is never applied to a
  reading the store answered, because the store runs a billing-retry grace of its own during
  which it reports an active entitlement whose date has already passed.
- `SubscriptionStatus.verification`, an `EntitlementVerification` of `.confirmed(at:)`,
  `.lastKnown(at:)` or `.unverified`. Replaying a cached entitlement is a rule, not a silent
  fallback, so the caller can see which of the three it is holding — and can tell "not
  subscribed" from "not known yet", which `.inactive` alone never distinguished.
- A `SubscriptionUI` product: `PaywallView` and the parts it is built from
  (`PaywallPage`, `PaywallPlanPicker`, `PaywallPlanRow`, `PaywallLegalFooter`,
  `PaywallLegalLinks`, `PaywallLabels`), plus `PreviewSubscriptionUseCase`. It depends on
  SwiftUI and `Subscription` only — no design system, and no colour, typeface or background
  choices. The billed amount is the largest text in every plan row and no parameter can change
  that, `PaywallLegalLinks` requires both the terms and the privacy URL, and several pages are
  paged through with an index. Until now the only `PaywallView` in this repository was a snippet
  inside the DocC article.

### Changed
- **Breaking.** `SubscriptionUseCaseImpl.init(configuration:)` now also takes
  `entitlementCache:`, with no default. Defaulting it to `UserDefaults.standard` would put the
  record where an extension cannot read it; defaulting it to the in-memory cache would keep the
  old behaviour under a new name. Both hide the choice, so the choice is required.
- **Breaking.** `SubscriptionStatus.init` and `SubscriptionConfiguration.init` take new
  parameters. Both have defaults, so call sites keep compiling, but the signatures changed.
- `getSubscriptionStatus()` answers from the cache before the store has replied, so `.inactive`
  early in a launch no longer means "nothing is known" by itself — read `verification` for that.
- `observeSubscriptionStatus()` stamps the statuses it yields, so a value taken from the stream
  carries the same provenance as one returned by `checkSubscriptionStatus()`.
- `syncUser(userId:)` drops the cached record along with the in-memory status when the identity
  differs from the one on record, and drops nothing when it is the same. The second half is what
  lets a relaunch out of signal keep the entitlement this device already confirmed.
- `clearUser()` clears the cache as well, so a signed-out account's entitlement does not come
  back on the next launch.
- DocC is built and hosted for both targets.

### Fixed
- A cold launch with no network reported every paying customer as unsubscribed. The entitlement
  lived only in an in-memory actor whose initial value was `.inactive`, and
  `checkSubscriptionStatus()` threw before it could write anything, so nothing ever replaced it.
  Where this did not happen, the RevenueCat SDK's own disk cache was answering — not a guarantee
  this package made.
- The test gate is back in CI. `.github/workflows/tests.yml` was removed on 2026-08-11, after
  1.0.5 had been tagged, which left that release's "Workflows synced to the shared template
  (tests, release-on-tag)" line describing something the repository no longer had. Every push
  and pull request now resolves dependencies fresh and runs `swift build` and `swift test`.

## [1.0.5] - 2026-07-19

### Added
- Tests for the entitlement decision, the annual-to-monthly price conversion, and the status
  cache, with an internal initializer as the injection seam.
- A DocC article covering getting started.
- A LICENSE file.

### Fixed
- The subscription observation task was never cancelled; it is now cancelled in `deinit`.

### Changed
- Doc comments and DocC rewritten in Japanese; README split into English and Japanese editions.
- Workflows synced to the shared template (tests, release-on-tag), replacing the previous
  auto-release workflow.
- DocC builds pinned to macOS 26 / Xcode 26 (Swift 6.2).

## [1.0.4] - 2025-11-09

### Fixed
- Automated release workflow messages (PR description, release notes, log output) made
  consistently Japanese.

## [1.0.3] - 2025-11-04

### Added
- DocC documentation generated and published to GitHub Pages: the Swift DocC plugin was added
  as a dependency, a GitHub Actions workflow builds and deploys the documentation, and the
  README links to it.

### Changed
- Documentation made easier to reach.

## [1.0.2] - 2025-02-11

### Changed
- README expanded with badges (Swift 6.0, platforms, SPM, licence), a quick start with
  complete code examples, real usage examples, error handling, and an explanation per example.

## [1.0.1] - 2025-02-11

### Added
- A separate LICENSE file carrying the MIT licence text.

### Changed
- The full licence text was removed from the README in favour of a reference to LICENSE.

## [1.0.0] - 2024-12-XX

### Added
- Initial release.
- RevenueCat integration.
- Checking and observing subscription status.
- Fetching available plans.
- Purchasing and restoring plans.
- Integration with user authentication.
- SwiftUI support (async/await, AsyncStream).
- Actor-based thread-safe design.
- iOS 17.0+ and macOS 14.0+ support.

[Unreleased]: https://github.com/no-problem-dev/swift-subscription/compare/1.0.5...HEAD
[1.0.5]: https://github.com/no-problem-dev/swift-subscription/compare/v1.0.4...1.0.5
[1.0.4]: https://github.com/no-problem-dev/swift-subscription/compare/v1.0.3...v1.0.4
[1.0.3]: https://github.com/no-problem-dev/swift-subscription/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/no-problem-dev/swift-subscription/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/no-problem-dev/swift-subscription/compare/1.0.0...v1.0.1
