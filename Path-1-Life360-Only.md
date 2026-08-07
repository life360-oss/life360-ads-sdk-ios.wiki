# Path 1 — Life360 Only

> **No Prebid Server.** The SDK requests a bid from Life360 only and renders it directly — no header-bidding auction, no ad server round trip.

## Initialize the SDK

Call `Life360Ads.initializeWithoutPrebid()` once at app launch, typically from `application(_:didFinishLaunchingWithOptions:)`. This skips the Prebid Server status check and tells every ad unit created afterward to skip the Prebid Server bid request entirely — only the Life360 request runs.

`PrebidMobile/Swift/Nativo/Life360Ads.swift`

```swift
import Life360AdsSDK

func application(
    _ application: UIApplication,
    didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?
) -> Bool {

    Life360Ads.initializeWithoutPrebid()

    return true
}
```

Optionally opt in to sharing precise device location with Life360 (independent of Prebid Server's own location sharing, which has no effect on this path):

```swift
Life360Ads.shared.shareGeoLocationWithNativo = true
```

## Request a banner ad

Construct a `BannerView` with a `configID` and an ad size, and call `loadAd()`. With no event handler supplied, the view falls back to a standalone handler that simply renders whichever creative the SDK receives — there is no ad-server round trip to wait on.

```swift
import Life360AdsSDK

let adSize = CGSize(width: 320, height: 50)
bannerView = BannerView(
    frame: CGRect(origin: .zero, size: adSize),
    configID: "YOUR_CONFIG_ID",
    adSize: adSize
)
bannerView?.delegate = self
view.addSubview(bannerView!)
bannerView?.loadAd()
```

Implement `BannerViewDelegate` to receive load callbacks:

```swift
extension MyViewController: BannerViewDelegate {
    func bannerView(_ bannerView: BannerView, didReceiveAdWithAdSize adSize: CGSize) {
        // Position/size the view using adSize.
    }

    func bannerView(_ bannerView: BannerView, didFailToReceiveAdWith error: Error) {
        // No Life360 demand for this request.
    }
}
```

> [!NOTE]
> **Distinguishing a Life360 win.** Conform to `NativoBannerViewDelegate` (which extends `BannerViewDelegate`) instead, if you want a separate callback fired specifically for Life360-rendered creatives — see [Life360-Specific Features](Life360-Specific-Features).

---
Next: [Path 2 — Prebid Server](Path-2-Prebid-Server)
