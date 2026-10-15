# Other Ad Formats

This wiki focuses on banner ads end-to-end, and interstitials for Path 3. Every ad format that upstream Prebid Mobile supports (native, rewarded, in-app native, video) is available unchanged, and participates in the same Life360 + Prebid Server bidding described in [Installation](Installation). Full API reference for each format is in the upstream [Prebid Mobile iOS documentation](https://docs.prebid.org/prebid-mobile/pbm-api/ios/code-integration-ios.html); only the module names and initializers change, per the table below.

| Format | Rendering class | Standalone / Prebid Server init | GAM init |
|---|---|---|---|
| Banner | `BannerView` | `init(frame:configID:adSize:)` | `init(configID:eventHandler:)` with `GAMBannerEventHandler` |
| Interstitial | `InterstitialRenderingAdUnit` | `init(configID:)` or `init(configID:minSizePercentage:)` | `init(configID:eventHandler:)` with `GAMInterstitialEventHandler` |

---
Next: [Distinguishing a Life360 win](Distinguishing-a-Life360-win)
