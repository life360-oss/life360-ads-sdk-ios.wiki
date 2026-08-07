# Path 3 — Prebid Server + Google Ad Manager

> **Life360 + Prebid Server compete for your existing GAM ad slots.** The SDK sets GAM targeting for the winning bid; GAM makes the final call and the SDK takes over rendering if a Prebid/Life360 bid wins.

## Install the GAM event handlers

In addition to `Life360AdsSDK`, add the `Life360AdsSDKGAMEventHandlers` product/pod (see [Installation](Installation)).

## Initialize the SDK

Initialize the Google Mobile Ads SDK and GAM utilities alongside Prebid, and report the GMA SDK version so the SDK can warn on unsupported GMA versions:

`InternalTestApp/PrebidMobileDemoRendering/AppDelegate.swift`

```swift
import GoogleMobileAds
import Life360AdsSDK
import Life360AdsSDKGAMEventHandlers

func application(
    _ application: UIApplication,
    didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?
) -> Bool {

    Prebid.shared.prebidServerAccountId = "YOUR_ACCOUNT_ID"

    let gmaVersion = string(for: MobileAds.shared.versionNumber)
    try? Prebid.initializeSDK(
        serverURL: "https://your-prebid-server.example.com/openrtb2/auction",
        gadMobileAdsVersion: gmaVersion
    ) { status, error in /* ... */ }

    MobileAds.shared.start(completionHandler: nil)
    GAMUtils.shared.initializeGAM()

    return true
}
```

## Request a banner ad

Build a `GAMBannerEventHandler` for your GAM ad unit ID and pass it to `BannerView`. The event handler is what lets the SDK send targeting to GAM and take over rendering on a passback:

`InternalTestApp/.../Adapters/Prebid/GAM/PrebidGAMBannerController.swift`

```swift
import GoogleMobileAds
import Life360AdsSDK
import Life360AdsSDKGAMEventHandlers

let eventHandler = GAMBannerEventHandler(
    adUnitID: "/YOUR/GAM_AD_UNIT_ID",
    validGADAdSizes: [NSValue(cgSize: CGSize(width: 320, height: 50))]
)

bannerView = BannerView(configID: "YOUR_CONFIG_ID", eventHandler: eventHandler)
bannerView?.delegate = self
view.addSubview(bannerView!)
bannerView?.loadAd()
```

## Request an interstitial ad

Interstitials follow the same pattern with `GAMInterstitialEventHandler` and `InterstitialRenderingAdUnit`:

`InternalTestApp/.../Adapters/Prebid/GAM/PrebidGAMInterstitialController.swift`

```swift
let eventHandler = GAMInterstitialEventHandler(adUnitID: "/YOUR/GAM_AD_UNIT_ID")

interstitial = InterstitialRenderingAdUnit(
    configID: "YOUR_CONFIG_ID",
    minSizePercentage: CGSize(width: 30, height: 30),
    eventHandler: eventHandler
)
interstitial?.delegate = self
interstitial?.loadAd()

// Later, once interstitial?.isReady == true:
interstitial?.show(from: self)
```

---
Next: [Switching Paths at Runtime](Switching-Paths-at-Runtime)
