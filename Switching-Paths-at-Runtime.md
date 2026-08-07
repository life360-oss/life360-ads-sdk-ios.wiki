# Switching Paths at Runtime

The SDK supports toggling Prebid Server demand on and off within a single app session by calling `Life360Ads.initializeWithoutPrebid()` and `Prebid.initializeSDK(...)` at different points in time.

> [!WARNING]
> **The flag is captured per ad unit, not read live.** Each `BannerView` / `InterstitialRenderingAdUnit` captures `Life360Ads.shared.prebidServerEnabled` at the moment it is *constructed*, and keeps that behavior for its entire lifetime — including auto-refresh. Re-initializing later only changes the behavior of ad units you create *after* that call; existing ad units keep running with whichever mode they were created under.

```swift
// Start Life360-only...
Life360Ads.initializeWithoutPrebid()

// This ad unit is Life360-only for its entire lifetime.
let firstBanner = BannerView(frame: frame, configID: configID, adSize: adSize)

// ...then add Prebid Server demand for anything created from here on:
try? Prebid.initializeSDK(serverURL: serverURL)

// This ad unit requests Life360 + Prebid Server demand.
let secondBanner = BannerView(frame: frame, configID: configID, adSize: adSize)
```

---
Next: [Other Ad Formats](Other-Ad-Formats)
