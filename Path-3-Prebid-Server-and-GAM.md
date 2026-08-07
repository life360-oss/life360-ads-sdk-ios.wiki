# Path 3 — Prebid Server + Google Ad Manager

> **Life360 + Prebid Server compete for your existing GAM ad slots.** The SDK sets GAM targeting for the winning bid; GAM makes the final call and the SDK takes over rendering if a Prebid/Life360 bid wins.

## How the GAM passback works

For a banner ad slot, the round trip between the SDK and GAM breaks down into these steps:

1. The SDK calls Prebid Server, which supplies one or more bids (competing against the Life360 bid — see [Installation](Installation)).
2. The SDK adds targeting values for the winning bid to the GMA SDK.
3. The GMA SDK calls GAM, which makes the ad decision.
4. If GAM selects the SDK's 3rd-party HTML creative for the banner:
   1. The GMA SDK writes HTML to a webview, loading `google_mobile_app_ads.js`.
   2. That script triggers a `PrebidAppEvent`.
   3. The app event triggers the SDK to take over rendering the creative:
      1. The SDK fires the Prebid Server win event.
      2. If a 3rd-party rendering SDK is in use, the SDK calls it to render the creative.
      3. Otherwise, the SDK writes the creative into an iframe inside its own internal `WebView`, replacing the GMA SDK's `WebView`.
         1. It injects `mraid.js` into the webview so the creative can listen for MRAID events (resize, etc.).
         2. It sends state to the creative (e.g. `viewable`), which may trigger impression tracking within the creative.

> [!NOTE]
> `GAMBannerEventHandler` (below) implements this entire flow for you — you don't need to touch `google_mobile_app_ads.js`, `PrebidAppEvent`, or `mraid.js` directly. See the [upstream Prebid documentation](https://docs.prebid.org/prebid-mobile/modules/rendering/ios-sdk-integration-gam.html) for the equivalent flow for interstitial, native, and video passbacks.

For the Ad Ops side of this — the GAM order, line item, and Third Party HTML creative that trigger this flow — see [GAM Line Item Setup](GAM-Line-Item-Setup).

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
