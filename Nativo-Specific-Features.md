# Nativo-Specific Features

## Distinguishing a Nativo win

`NativoBannerViewDelegate` extends `BannerViewDelegate` with a Nativo-specific load callback, useful when your app needs to treat a Nativo win differently from a regular display win:

`PrebidMobile/Swift/Nativo/NativoBannerViewDelegate.swift`

```swift
extension MyViewController: NativoBannerViewDelegate {
    func bannerView(_ bannerView: BannerView, didReceiveNativoAdWithSize adSize: CGSize) {
        // Fires instead of bannerView(_:didReceiveAdWithAdSize:) for a Nativo win.
    }
}
```

Delegates that only conform to plain `BannerViewDelegate` need no changes — they keep receiving `bannerView(_:didReceiveAdWithAdSize:)` for every win, Nativo or not. Nativo `standardDisplay` bids also go through the regular display path regardless of which delegate protocol you use.

## Owned & Operated ads

Direct Nativo ad campaigns are supported via an `isOwnedOperated` signal on the bid response. When present, the SDK bypasses the auction entirely and renders the Nativo creative immediately — no Prebid Server call and no GAM round trip, even on [Path 2](Path-2-Prebid-Server) or [Path 3](Path-3-Prebid-Server-and-GAM).

## Sharing location with Nativo

`shareGeoLocationWithNativo` is independent of Prebid's own `shareGeoLocation` flag — set it explicitly if you want Nativo to receive ORTB `geo` parameters for improved targeting:

```swift
Life360Ads.shared.shareGeoLocationWithNativo = true
```

---
Next: [FAQ](FAQ)
