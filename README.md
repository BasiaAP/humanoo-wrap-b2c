# Humanoo 2026 look back (B2C)

A 9-slide story page (Spotify-Wrapped style) that shows what was new in Humanoo in 2026. Every feature slide ends in a button that opens that feature in the app. It is generic: no personal data, no login.

It is one static page: `index.html` plus `fonts/` and `assets/`. No build step, no external requests (fonts are self-hosted).

## Run and test it

**On your machine:** open `index.html`, or serve the folder with any static server. Add `?debug=1` to the URL:

- A panel in the corner lists every event the page sends, with its properties.
- A CTA tap shows the link it would open instead of leaving the page.
- The panel also shows whether the Amplitude snippet is loaded.

**Inside the app:** host the page on `pages.humanoo.com` and open it as an `externalLink` teaser (it opens in the in-app WebView). Use `?debug=1&nav=1` to get the event panel and real navigation, so you can check that each CTA lands in the right place.

## How a CTA reaches the app

`WebViewController.handleSpecialLink` (eh-ios) cancels any navigation to `hum-monthly-teaser://` and sends the query string through the normal deeplink handler (`AppDelegate.goTo`), the same path as a push notification. The page therefore opens:

```
hum-monthly-teaser://wrap?type=internal&goTo=<value>[&id=<id>]
```

`<value>` is a `Link.InternalDestination` (`e-Therapists/Model/Message.swift`). The destinations are configured in one place: the `CTA` object at the top of the script in `index.html`.

If a user is logged out, the app stores the link and runs it after login (existing behaviour of `goTo`).

## CTA destinations

Checked against eh-ios `main` (checkout from 2026-10-27, so please re-check against the current release).

| CTA button | Slide | Should open | `goTo` today | Status |
|---|---|---|---|---|
| Chat with Zoya | Zoya, Outro | Zoya chat | none (Zoya opens only from the floating button) | **Missing**: new destination needed. Falls back to Home. |
| Open Company tab | Company tab | Home, "Your company" sub-tab | none (`HomeTab.yourCompany` exists, but only `home` > For you is reachable) | **Missing**: e.g. `homeCompany` > `.home(destination: .selectHomeTab(.yourCompany))`. Falls back to Home. |
| Connect health data | Health data | Connect-tracker flow (Apple Health / Health Connect) | `connectTracker` | Ready. Please confirm it shows Apple Health and Health Connect, not only the Fitbit migration. |
| Play today's quiz | Daily Quiz, Outro | Today's Daily Quiz | none found in eh-ios | **Missing**: need the entry point or content ID from the Daily Quiz team. Falls back to Home. |
| Join a challenge | Challenges | Challenges tab | `challenges` (no `id`) | Ready |
| Listen now | Podcast | Latest podcast episode or the podcast list | none found (podcast is a content type in eh-be) | **Missing**: need a content ID or a list destination. Falls back to Home. |
| Browse programs | Programs | Programs list (Discover) | `programCarouselList` | Ready |
| Back to Humanoo / close (X) | Outro, top bar | Home > For you | `home` | Ready |

**Fallback rule:** while a destination is `missing`, its CTA opens Home so the tap never dead-ends. Once the app supports the destination, set `goTo` (and `id` if needed) for that key and change `status` to `'ready'`. Nothing else in the page changes.

## Tracking plan

The app cannot see what happens inside the page, so the page needs its **own Amplitude snippet**. The marker is in `<head>`: paste the snippet from the frontend team there. `track()` already calls `window.amplitude.track` and does nothing if it is missing. Event and property names below are proposals: rename them to match the Amplitude naming convention before the first release.

Sent with every event: `wrap_id` (`b2c-2026-look-back`) and `wrap_version`.

| Event | When | Properties |
|---|---|---|
| `Wrap Opened` | Page loaded | `total_slides` |
| `Wrap Slide Viewed` | A slide becomes visible (auto-advance, tap, key) | `slide_number` (1-9), `slide_name`, `total_slides`, `is_revisit` (true when going back to a slide already seen) |
| `Wrap CTA Clicked` | Tap on a feature button | `cta`, `cta_label`, `slide_number`, `slide_name`, `go_to` (the destination actually used), `destination_ready` (false = fell back to Home) |
| `Wrap Completed` | The last slide is shown, once per visit | `total_slides` |
| `Wrap Exited` | Once per visit, when the user leaves | `reason`: `close_button` / `cta` / `left_page` (native back or app backgrounded), `slide_number`, `slide_name`, `furthest_slide`, `total_slides` |

Slide names: `intro`, `zoya`, `company`, `health`, `quiz`, `challenges`, `podcast`, `programs`, `outro`.
CTA keys: `zoya`, `company`, `health`, `quiz`, `challenges`, `podcast`, `programs`, `home`.

Useful questions this answers: how many open the page (`Wrap Opened`), where they drop off (`Wrap Slide Viewed` by `slide_number`), which feature button gets tapped (`Wrap CTA Clicked` by `cta`), and how many reach the end.

**Not answerable from the page alone:** whether the user then used the feature. That needs the app's own events (for example, Zoya chat started) joined by user. The page has no user ID: passing one is an open question for the personalised version.

## Open questions

1. Frontend: who adds the Amplitude snippet, with which API key and project? EU data region?
2. App team: add `goTo` values for Zoya, Company tab, Daily Quiz and Podcast (table above).
3. App team: confirm `connectTracker` is the right target for "Connect health data".
4. Is a host allowlist or a WebView CSP applied to `pages.humanoo.com` teasers? (Not seen in eh-ios code.)
5. Content: the numbers (36 challenges and the 12/11/7/6 split, 92 quizzes, 276 questions, 12 programs) come from the B2B year-in-review files. Data must confirm they hold for Humanoo B2C before release.

## Files

- `index.html`: the whole page (slides, styles, script, config)
- `fonts/`: Archivo, Inter (self-hosted woff2) and Open Sans (Zoya chat bubbles)
- `assets/zoya.png`: Zoya avatar
