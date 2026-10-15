# Installation

## Choosing an integration path

This wiki documents three supported integration paths. Pick the one that matches how your app serves ads today — then install only the modules that path needs (below).

| Path | Use when… | What you get |
|---|---|---|
| **1** | You want Life360 demand only, with no header-bidding auction and no third-party ad server. | The SDK requests a bid from the Life360 ad server and renders it directly. No Prebid Server call is made. |
| **2** | You want Prebid Server's header-bidding auction (plus Life360 as an extra demand source), and the SDK's own rendering engine — without routing through an ad server like GAM. | The SDK requests bids from both Life360 and Prebid Server, picks the winner, and renders it itself. |
| **3** | You already serve ads through Google Ad Manager and want Prebid Server + Life360 demand competing for those same ad slots. | The SDK requests bids from Life360 and Prebid Server, sets GAM targeting for the winner, lets GAM make the final call, and renders the SDK's creative if a Prebid/Life360 bid wins the GAM auction. |

See [Path 1](Path-1-‐-Life360-Only), [Path 2](Path-2-‐-Prebid-Server), and [Path 3](Path-3-‐-Prebid-Server-and-GAM) for full setup instructions.

Already integrated with upstream Prebid Mobile iOS? See the [Migration Guide](https://github.com/life360-oss/life360-ads-sdk-ios/blob/develop/MIGRATION.md) — for most apps it is a mechanical dependency- and import-rename with no source changes.

## Swift Package Manager

Add the package in Xcode via **File > Add Package Dependencies…** using the repository URL

```
https://github.com/life360-oss/life360-ads-sdk-ios.git
```

then check the products your integration path needs:

| Product | Required for |
|---|---|
| `Life360AdsSDK` | All three paths (core SDK, Life360 demand, Prebid Server client). |
| `Life360AdsSDKGAMEventHandlers` | Path 3 only — GAM event handlers. |
| `Life360AdsSDKAdMobAdapters` | Optional — AdMob mediation adapter, not covered by this guide. |
| `Life360AdsSDKMAXAdapters` | Optional — AppLovin MAX mediation adapter, not covered by this guide. |

## CocoaPods

Pull only the pods your integration path needs; `Life360AdsSDK` is the only one required for Paths 1 and 2:

```ruby
platform :ios, '15.0'

target 'MyAmazingApp' do
    use_frameworks!
    pod 'Life360AdsSDK'                       # Paths 1, 2, and 3
    pod 'Life360AdsSDKGAMEventHandlers'       # Path 3 only
end
```

> [!NOTE]
> **Import names.** Every source file that touches the SDK imports `Life360AdsSDK` (and `Life360AdsSDKGAMEventHandlers` for Path 3). Class names are unchanged from upstream Prebid Mobile — e.g. `Prebid`, `Targeting`, `BannerView`, `InterstitialRenderingAdUnit`, `GAMUtils`.

---
Next: [Path 1 — Life360 Only](Path-1-‐-Life360-Only)
