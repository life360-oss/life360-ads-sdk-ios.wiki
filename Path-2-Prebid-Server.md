# Path 2 — Prebid Server

> **Prebid Server's header-bidding auction, rendered by the SDK.** Life360 and your configured demand partners compete; the SDK renders the winner itself with no ad server involved.

## Initialize the SDK

Set your Prebid Server account ID and call one of the `Prebid.initializeSDK(serverURL:...)` overloads. Any of these overloads also re-arms Prebid Server demand if `Life360Ads.initializeWithoutPrebid()` ran earlier in the session (see [Switching Paths at Runtime](Switching-Paths-at-Runtime)).

`PrebidMobile/Swift/ConfigurationAndTargeting/Prebid.swift`

```swift
import Life360AdsSDK

func application(
    _ application: UIApplication,
    didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?
) -> Bool {

    Prebid.shared.prebidServerAccountId = "YOUR_ACCOUNT_ID"

    let serverURL = "https://your-prebid-server.example.com/openrtb2/auction"
    try? Prebid.initializeSDK(serverURL: serverURL) { status, error in
        switch status {
        case .succeeded:
            print("Prebid successfully initialized")
        case .failed:
            print("Prebid initialization failed: \(error?.localizedDescription ?? "")")
        default:
            break
        }
    }

    return true
}
```

Optionally share device location with Prebid Server and its demand partners (distinct from `shareGeoLocationWithNativo`):

```swift
Prebid.shared.shareGeoLocation = true
```

## Request a banner ad

The call is identical to Path 1 — construct a `BannerView` the same way. Now that Prebid Server demand is enabled, the SDK also requests a bid from Prebid Server and picks whichever of Life360 / Prebid Server wins before rendering:

```swift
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

> [!NOTE]
> **Same config ID for both demand sources.** You do not need a separate Life360 placement identifier — the `configID` you pass to `BannerView` is used to resolve both the Prebid Server stored request and the Life360 bid request.

---
Next: [Path 3 — Prebid Server + Google Ad Manager](Path-3-Prebid-Server-and-GAM)
