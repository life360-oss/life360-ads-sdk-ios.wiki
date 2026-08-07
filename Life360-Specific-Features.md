# Life360-Specific Features

## Distinguishing a Life360 win

`NativoBannerViewDelegate` extends `BannerViewDelegate` with a Life360-specific load callback, useful when your app needs to treat a Life360 win differently from a regular display win:

`PrebidMobile/Swift/Nativo/NativoBannerViewDelegate.swift`

```swift
extension MyViewController: NativoBannerViewDelegate {
    func bannerView(_ bannerView: BannerView, didReceiveNativoAdWithSize adSize: CGSize) {
        // Fires instead of bannerView(_:didReceiveAdWithAdSize:) for a Life360 win.
    }
}
```

Delegates that only conform to plain `BannerViewDelegate` need no changes — they keep receiving `bannerView(_:didReceiveAdWithAdSize:)` for every win, Life360 or not. Life360 `standardDisplay` bids also go through the regular display path regardless of which delegate protocol you use.

## Owned & Operated ads

Direct Life360 ad campaigns are supported via an `isOwnedOperated` signal on the bid response. When present, the SDK bypasses the auction entirely and renders the Life360 creative immediately — no Prebid Server call and no GAM round trip, even on [Path 2](Path-2-Prebid-Server) or [Path 3](Path-3-Prebid-Server-and-GAM).

## Sharing location with Life360

`shareGeoLocationWithNativo` is independent of Prebid's own `shareGeoLocation` flag — set it explicitly if you want Life360 to receive ORTB `geo` parameters for improved targeting:

```swift
Life360Ads.shared.shareGeoLocationWithNativo = true
```

---
Next: [FAQ](FAQ)
