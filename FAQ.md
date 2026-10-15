# FAQ

### Does the Life360 Ads SDK use OMID / OM SDK?

Yes, and the SDK is [IAB certified](https://iabtechlab.com/compliance-programs/compliant-companies/#omsdk-compliance) with partner name Life360. You can expect support for third party tracking tags for web display, web video, and native display ad types.

### Does the Life360 Ads SDK support multi-format bidding?

Not currently. The SDK uses Prebid Rendering (rather than bidding-only with GAM rendering), which does not support multi-format bidding at this time.

### Can I use Paths 2 and 3 at the same time for different ad slots?

Yes — a `BannerView`/`InterstitialRenderingAdUnit` constructed without an event handler follows [Path 2](Path-2-‐-Prebid-Server)'s standalone rendering; one constructed with a `GAM*EventHandler` follows [Path 3](Path-3-‐-Prebid-Server-and-GAM). Both can coexist in the same app, since the choice is made per ad unit, not globally.

### Where do I go for base Prebid Mobile API documentation?

This fork keeps the entire upstream Prebid Mobile public API surface intact. For anything not specific to Life360 demand (targeting, native ad assets, video parameters, rewarded ads, GDPR/CCPA consent, etc.), see the official [Prebid Mobile iOS documentation](https://docs.prebid.org/prebid-mobile/pbm-api/ios/code-integration-ios.html).

### Does the SDK provide an Apple Privacy Manifest?

No, because the Prebid SDK is an open-source SDK, that doesn’t have a single domain to send bid requests.
However, here is the list of items that the app developer can add to the application’s privacy manifest to cover Prebid SDK activity and data consumption:

* `NSPrivacyTracking` - true. Because Prebid SDK collects IDFA.
* `NSPrivacyTrackingDomains` - the tracking domain for the PBS, plus `exchange.postrelease.com`, the Life360 exchange that every integration path requests bids from.

Pay attention - if `NSPrivacyTracking` is true, the tracking domain is provided, and the user doesn’t allow the app to track him or her, iOS will block the bid requests. Prebid SDK supports tracking and non-tracking endpoints. See [SDK initialization](https://docs.prebid.org/prebid-mobile/pbm-api/ios/code-integration-ios.html#handling-tracking-domains) for more details.

The Life360 exchange has no separate non-tracking endpoint. If `exchange.postrelease.com` is listed and the user declines tracking, iOS blocks the Life360 bid request: on Paths 2 and 3 only Prebid Server demand competes, and on Path 1 no ad is returned.

* `NSPrivacyCollectedDataTypes` array should contain the following `NSPrivacyCollectedDataType` items: `NSPrivacyCollectedDataTypePreciseLocation`, `NSPrivacyCollectedDataTypeCoarseLocation`,`NSPrivacyCollectedDataTypeDeviceID`, `NSPrivacyCollectedDataTypeProductInteraction`, `NSPrivacyCollectedDataTypeAdvertisingData`.

The values for `NSPrivacyCollectedDataTypeLinked` and `NSPrivacyCollectedDataTypeTracking` in each entry depend on your demand partners, you should consult with them to provide proper info. Neither SDK nor Server uses these data for tracking or linking.
The `NSPrivacyCollectedDataTypePurposes` array should contain `NSPrivacyCollectedDataTypePurposeThirdPartyAdvertising` and/or other purposes your demand partners require.

* `NSPrivacyAccessedAPITypes` array should contain the `NSPrivacyAccessedAPICategoryUserDefaults` item. The `NSPrivacyAccessedAPITypeReasons` for this item should contain `CA92.1` value.
