# GAM Line Item Setup (Ad Ops)

This page is for the Ad Ops side of [Path 3 — Prebid Server + Google Ad Manager](Path-3-Prebid-Server-and-GAM): setting up the GAM order, line item, and creative that receive the passback when a Prebid/Life360 bid wins. It covers **banner only** — based on Prebid's [AdOps Guide to setting up GAM for Prebid-Rendered Mobile](https://docs.prebid.org/adops/mobile-rendering-gam-line-item-setup.html).

## Orders and line items

Orders and line items are set up the same way as any other Prebid Server + GAM integration — targeting by key-values, price priority, etc. all work as they normally would. See Prebid's [GAM with Prebid step-by-step guide](https://docs.prebid.org/adops/step-by-step.html) for Advertiser, Order, and Line Item configuration, then come back here for the creative.

## Creative setup — banner

For a display banner, the line item's creative type is **Third Party HTML** — not the Prebid Universal Creative used in web integrations. The SDK doesn't need GAM to deliver any markup to render; it only needs a signal from the GMA SDK that a winning ad is ready:

```html
<script src="https://media.admob.com/api/v1/google_mobile_app_ads.js"></script>
<script>admob.events.dispatchAppEvent("PrebidAppEvent","%%PATTERN:bidid%%");</script>
```

Paste this as the creative's HTML code. The creative size should match the banner ad size(s) the line item targets — the same sizes you pass to `validGADAdSizes` when constructing `GAMBannerEventHandler` (see [Path 3](Path-3-Prebid-Server-and-GAM)).

> [!NOTE]
> This is the exact `PrebidAppEvent` signal described in [Path 3's "How the GAM passback works"](Path-3-Prebid-Server-and-GAM#how-the-gam-passback-works) — when GAM serves this creative, the GMA SDK dispatches the app event, and `GAMBannerEventHandler` takes over rendering the real winning creative. If this event handler doesn't receive the signal, GAM's own `GADBannerView` renders normally instead.

## Further reading

Interstitial, native, video, and Rewarded Video creative setup are not covered here — see the [upstream Prebid AdOps guide](https://docs.prebid.org/adops/mobile-rendering-gam-line-item-setup.html) for those.
