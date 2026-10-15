
## Life360BannerViewDelegate

When an ad from Life360 wins the auction, rendering rules are applied to make the ad expand to fit its container, helping the ad look more native to your app. 

`Life360BannerViewDelegate` extends `BannerViewDelegate` with a Life360-specific load callback, useful when your app needs to treat a Life360 win differently from a regular display win:

`PrebidMobile/Swift/Life360/Life360BannerViewDelegate.swift`

```swift
extension MyViewController: Life360BannerViewDelegate {
    func bannerView(_ bannerView: BannerView, didReceiveLife360AdWithSize adSize: CGSize) {
        // Fires instead of bannerView(_:didReceiveAdWithAdSize:) for a Life360 win.
    }
}
```

Delegates that only conform to plain `BannerViewDelegate` need no changes — they keep receiving `bannerView(_:didReceiveAdWithAdSize:)` for every win, including Life360 ads. 


---
Next: [FAQ](FAQ)
