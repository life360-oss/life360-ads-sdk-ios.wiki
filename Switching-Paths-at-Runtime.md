# Switching Paths at Runtime

The SDK supports toggling Prebid Server demand off within a single BannerView instance by setting  `BannerView.adUnitConfig.prebidServerEnabled` to false.

```swift
// Initialize Prebid as normal
try? Prebid.initializeSDK(serverURL: serverURL)

// Create your banner view and update the config
let life360OnlyBanner = BannerView(frame: frame, configID: configID, adSize: adSize)
life360OnlyBanner.adUnitConfig.prebidServerEnabled = false
```

### Disable Prebid Globally

If you wish to simply use the Life360 Ads SDK without Prebid entirely, you can use the Life360 init method  `Life360Ads.initializeWithoutPrebid()`. Each new BannerView created after this point will set `prebidServerEnabled` to false for its lifetime.

```swift
// Start Life360-only...
Life360Ads.initializeWithoutPrebid()

// This ad unit is Life360-only for its entire lifetime.
let firstBanner = BannerView(frame: frame, configID: configID, adSize: adSize)

```

---
Next: [Other Ad Formats](Other-Ad-Formats)
