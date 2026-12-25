---
name: helium
description: Use when building or integrating paywalls into iOS, Android, React
  Native, or Flutter apps; setting up A/B testing and paywall experiments;
  configuring revenue tracking and analytics; or managing paywall targeting and
  personalization. Agents should reach for this skill when working on app
  monetization, paywall design, subscription management, or revenue analytics.
metadata:
  mintlify-proj: helium
  version: "1.0"
---

# Helium Skill

## Product summary

Helium manages paywalls for iOS, Android, React Native, and Flutter without app updates. The SDK fetches configuration at app launch, presents a paywall when your app fires a trigger, and reports purchase and lifecycle events. Dashboard workflows connect triggers to paywalls, targeting, and experiments. Primary docs: https://docs.tryhelium.com

## When to use

Reach for this skill when:
- Integrating Helium SDK into a mobile app (iOS, Android, React Native, Flutter)
- Creating or editing paywalls in the Helium dashboard
- Setting up A/B tests or experiments on paywalls
- Configuring revenue tracking via webhooks (App Store, Google Play, RevenueCat)
- Connecting analytics providers (Mixpanel, Amplitude, PostHog, Statsig)
- Implementing paywall targeting based on user traits or audiences
- Handling paywall events in app code (open, close, purchase, custom actions)
- Querying Helium data via the Data Access API
- Troubleshooting paywall display, purchase flow, or event forwarding issues

## App2Web

When troubleshooting, first copy the full error verbatim, including codes and punctuation. Redact secrets but don't shorten the rest. Don't guess the cause or say “probably.” Give one check and say what result would settle it. If you can't verify an SDK method, event, or API name, link to the platform docs instead of inventing one.

Load the [App2Web agent playbook](https://docs.tryhelium.com/guides/app2web-agent-playbook) for web checkout setup and symptoms, including missing paywalls before sign-in, provider approval, localized prices, experiments and second try, subscription management, and restoring access. Use MCP `get_doc` with `page: "guides/app2web-agent-playbook"`, or open the link. Use the [App2Web guide](https://docs.tryhelium.com/web-checkout/overview) for the setup order and manual checks if the playbook is unavailable. Only use tools listed by the connector and confirm the organization before reading account data.

For swapping or unlinking a web paywall, see [Change or remove the link](https://docs.tryhelium.com/guides/build-app2web-paywall#change-or-remove-the-link).

If you can't open the playbook, give the relevant manual check:

- Apple purchase sheet instead of browser: first check the installed iOS build's fallback reason, whether it sets a custom user ID before presentation, and whether it calls `enableExternalWebCheckout` for the provider. Then check that the published in-app paywall's purchase action uses the intended web product, not an App Store product.
- Web checkout product unavailable: check the product and price selected on the linked, published hosted paywall.
- Charge unverified: say **Provider payment: not observed.** Check the matching provider transaction, not a return link or SDK entitlement.
- Paid but locked: say **Same-user access: not observed.** Check that user's entitlement in the environment the installed build uses. Don't retry the payment.
- Manage, cancel, or refund: use the matching provider portal or ask authorized support to check the original transaction. Verify the cancellation date, refund status, and app access separately.
- Restore after reinstall or purchase before sign-in: match the original purchase to the signed-in app account and check its entitlement. Native restore doesn't verify web access. If you can't check access, say **Same-user access: not observed.** Don't pay again.
- Paddle approval pending: check account verification in Paddle. Use sandbox only if Helium has enabled it for the organization and it's connected; otherwise use simulation. Synced products don't prove live approval.

## Quick reference

### SDK initialization (all platforms)

| Platform | Package | Minimum Version | Init Location |
|----------|---------|-----------------|----------------|
| iOS | Swift Package Manager or CocoaPods | iOS 15+ | App delegate, scene delegate, or SwiftUI app init |
| Android | Gradle | Kotlin | Application onCreate or composable init |
| React Native | npm (@tryheliumai/paywall-sdk-react-native or expo-helium) | React Native 0.70+ | App root component |
| Flutter | pub.dev (helium_flutter) | Flutter 3.0+ | App initialization |

### Core SDK methods

| Task | iOS | Android | React Native | Flutter |
|------|-----|---------|--------------|---------|
| Initialize | `Helium.shared.initialize(apiKey:)` | `Helium.initialize(context, apiKey)` | `initialize({ apiKey })` | `HeliumFlutter().initialize(apiKey)` |
| Present paywall | `Helium.shared.presentPaywall(trigger:)` | `Helium.presentPaywall(trigger)` | `presentUpsell({ triggerName })` | `HeliumFlutter().presentUpsell(context: context, trigger: 'my_paywall')` |
| Set user ID | `Helium.identify.userId = "id"` | `Helium.identify.userId = "id"` | `setUserId("id")` | `HeliumFlutter().setUserId("id")` |
| Set user traits | `Helium.identify.setUserTraits(traits)` | `Helium.identify.setUserTraits(traits)` | `setUserTraits(traits)` | `HeliumFlutter().setUserTraits(traits)` |
| Check entitlement | `Helium.entitlements.hasAnyActiveSubscription()` | `Helium.entitlements.hasAnyActiveSubscription()` | `hasAnyActiveSubscription()` | `HeliumFlutter().hasAnyActiveSubscription()` |

### Dashboard configuration

| Item | Location | Purpose |
|------|----------|---------|
| API Key | Account → API Keys | Required for SDK initialization |
| Products | Integrations > Products | Sync App Store and Google Play products |
| Paywalls | Paywalls tab | Design paywall UI and select products |
| Workflows | Workflows tab | Link triggers to paywalls with targeting |
| Triggers | Workflows tab | Create unique identifiers for paywall locations |
| Experiments | Experiments tab | Set up A/B/n tests on paywalls |
| Revenue Tracking | Integrations > Revenue | Connect webhooks for purchase events |
| Analytics | Integrations > Analytics | Forward events to Mixpanel, Amplitude, PostHog, Statsig |
| Targeting | Targeting tab | Define audiences by language, device, custom traits |

### Event types

| Event | When Fired | Key Parameters |
|-------|-----------|-----------------|
| `paywallOpen` | Paywall displayed | triggerName, paywallName, loadTimeTakenMS |
| `paywallClose` | Paywall removed (dismiss or purchase) | triggerName, paywallName |
| `paywallDismissed` | User explicitly dismisses | triggerName, paywallName, dismissAll |
| `purchasePressed` | Purchase button tapped | productId, triggerName, paywallName |
| `purchaseSucceeded` | Purchase completed | productId, triggerName, storeKitTransactionId |
| `purchaseFailed` | Purchase failed | productId, triggerName, error |
| `paywallsDownloadSuccess` | Config fetched at launch | downloadTimeTakenMS, numAttempts |
| `userAllocated` | User assigned to experiment | experimentInfo (variant, audience, hash details) |

## Decision guidance

### When to use StoreKit vs RevenueCat vs custom handling

| Scenario | Use | Why |
|----------|-----|-----|
| New app, no existing purchase system | StoreKit (default) | Helium handles purchases out of the box; simplest setup |
| Already using RevenueCat | RevenueCat delegate | Keeps purchase logic centralized; Helium syncs with RevenueCat |
| Custom purchase backend | Custom delegate | Full control; implement `HeliumPaywallDelegate` protocol |
| Forwarding App Store notifications | Forward to Helium webhook | Helium receives every notification type; your backend stays in control |

### When to use App Store Server Notifications vs RevenueCat vs Google Play RTDN

| Platform | Scenario | Recommendation |
|----------|----------|-----------------|
| iOS | Using StoreKit | App Store Server Notifications (direct) |
| iOS | Using RevenueCat | RevenueCat webhooks |
| iOS | Custom backend | Forward App Store notifications to Helium webhook |
| Android | Not using RevenueCat | Google Play Real-Time Developer Notifications |
| Android | Using RevenueCat | RevenueCat webhooks |

### When to use paywall traits vs user traits

| Use Case | Use | Why |
|----------|-----|-----|
| Personalize copy/pricing per user | Paywall traits | Passed at presentation time; overrides user traits |
| Segment users for targeting | User traits | Set once; used for audience matching and analytics |
| Both needed | Both | User traits as defaults; paywall traits override for specific presentation |

## Workflow

### Typical integration workflow

1. **Create Helium account** — Sign up at app.tryhelium.com; find your API key under **Account → API Keys**.

2. **Sync products** — Go to Integrations > Products; sync App Store and/or Google Play products.

3. **Design paywall** — Click Paywalls tab; create new paywall; select products and edit UI with visual editor.

4. **Create workflow and trigger** — Go to Workflows tab; create workflow; add trigger (e.g., "premium_upsell"); link to paywall.

5. **Install SDK** — Add Helium package to your project (SPM, CocoaPods, npm, or pub.dev depending on platform).

6. **Initialize SDK** — On iOS, call `Helium.shared.initialize(apiKey:)` at app launch (before presenting paywalls).

7. **Present paywall** — On iOS, call `Helium.shared.presentPaywall(trigger:)` where the paywall should appear.

8. **Set up revenue tracking** — Go to Integrations > Revenue; choose one option (App Store Server Notifications, RevenueCat, or Google Play RTDN); configure webhooks.

9. **Set up analytics** — Go to Integrations > Analytics; select provider (Mixpanel, Amplitude, PostHog, Statsig); enter credentials.

10. **Test on device** — Use paywall previews (iOS only) or test purchases; verify events flow to analytics and revenue dashboard.

11. **Set up fallbacks** — Download fallback paywall bundle from dashboard; include in app for offline display.

12. **Roll out gradually** — Use feature flag to split users; start at 5%, validate data, then ramp to 100%.

### Handling paywall events

1. **Define event handlers** — Create `PaywallEventHandlers` (or equivalent for your platform) with closures for events you care about.

2. **Pass to presentPaywall** — Include handlers in the paywall presentation call.

3. **React in app** — Handle `onPurchaseSucceeded`, `onDismissed`, `onCustomPaywallAction`, etc. to update UI or navigate.

4. **Track custom actions** — If paywall editor defines custom actions, listen for `onCustomPaywallAction` and extract `actionName` and `params`.

### Setting up targeting and experiments

1. **Define audiences** — Go to Targeting tab; create audience by language, device, custom user traits, or other dimensions.

2. **Create experiment** — Go to Experiments tab; select paywall; create A/B test with two variants; assign audiences.

3. **Set allocation** — Choose percentage split (e.g., 50/50); set start/end dates.

4. **Monitor results** — Check dashboard analytics; compare conversion rates by variant.

5. **Roll winner** — Once significant, update workflow to show winning paywall to all users; end experiment.

## Common gotchas

- **Initialize before presenting** — Call `Helium.initialize()` before any `presentPaywall()` call, or paywall will not display. Do this at app launch.

- **Trigger names must exist** — The trigger string passed to `presentPaywall()` must match a trigger created in the Helium dashboard workflow. Typos silently skip the paywall.

- **Revenue tracking is critical** — Without webhooks configured, Helium cannot track purchases or show revenue metrics. Set this up before going live.

- **Fallback paywalls are optional but recommended** — If a paywall fails to load and no fallback is provided, the user sees nothing. Always include fallback bundles.

- **User traits must be set before initialize** — Set `Helium.identify.userId` and `Helium.identify.setUserTraits()` before calling `initialize()` for consistent targeting and analytics.

- **Event listeners must be held strongly** — Listeners are held weakly; if you don't keep a strong reference (e.g., in a singleton), they will be deallocated and events won't fire.

- **Don't couple webhook response to forward** — When forwarding App Store notifications to Helium, wrap the forward in try/catch that only logs; never throw or change the status returned to Apple.

- **Paywall traits need default values** — In the paywall editor, always provide a default value for each trait in case the app doesn't pass one.

- **Analytics events take time** — Event batches can take a few minutes to appear in your analytics provider; don't expect real-time delivery.

- **Data Access is read-only** — The Data Access API only supports SELECT queries; you cannot INSERT, UPDATE, or DELETE.

- **RevenueCat appUserID sync** — If you change RevenueCat's appUserID at runtime, call `Helium.identify.revenueCatAppUserId = Purchases.shared.appUserID` to keep Helium in sync.

- **Experiment allocation is deterministic** — Users are assigned to variants based on a hash of their user ID; the same user always sees the same variant.

## Verification checklist

Before submitting work or going live:

- [ ] API key is correctly set in SDK initialization
- [ ] Trigger name in code matches trigger created in dashboard
- [ ] Paywall is published and linked to workflow
- [ ] Products are synced and attached to paywall
- [ ] SDK initialization happens before any paywall presentation
- [ ] Paywall displays on device (use preview or test build)
- [ ] Purchase flow completes without errors
- [ ] Revenue webhook is configured and receiving events
- [ ] Analytics integration is set up and events appear in provider
- [ ] User traits are set before initialize if using targeting
- [ ] Fallback paywall bundle is included in app
- [ ] Event handlers are attached if custom logic is needed
- [ ] Experiment allocation is visible in event data if running A/B test
- [ ] No typos in trigger names or product IDs
- [ ] Entitlement checks work if gating premium features

## Resources

- **Comprehensive page listing:** https://docs.tryhelium.com/llms.txt
- **SDK Overview:** https://docs.tryhelium.com/sdk/overview
- **Revenue Reporting:** https://docs.tryhelium.com/guides/revenue-reporting
- **Helium Events Reference:** https://docs.tryhelium.com/guides/helium-events

---

> For additional documentation and navigation, see: https://docs.tryhelium.com/llms.txt
