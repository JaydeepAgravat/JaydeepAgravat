<h1 align="center">Jaydeep Agravat</h1>

<p align="center">
  <b>React Native engineer.</b> I was the only mobile engineer on a live quick-commerce app with 50K+ downloads,<br>
  and I fix the open-source libraries React Native apps are built on.
</p>

<p align="center">
  <b>Open to React Native roles · remote or relocation</b> · Gujarat, India
</p>

<p align="center">
  <a href="mailto:jaydeepagravat94583@gmail.com"><b>Email me</b></a> ·
  <a href="https://jaydeep-agravat-portfolio.vercel.app/"><b>Portfolio</b></a> ·
  <a href="https://www.linkedin.com/in/jaydeep-agravat-0951aa334/">LinkedIn</a> ·
  <a href="https://x.com/AgravatJay71291">X</a>
</p>

---

### The 20-second version

<table>
<tr>
<td width="25%" align="center" valign="top"><h3>50K+</h3><sub>downloads on the app I owned</sub></td>
<td width="25%" align="center" valign="top"><h3>11</h3><sub>store releases in four months, Android and iOS</sub></td>
<td width="25%" align="center" valign="top"><h3>99.87%</h3><sub>crash-free users<br>(Google Play vitals, 28 days)</sub></td>
<td width="25%" align="center" valign="top"><h3>4 · 1 · 5</h3><sub>open-source PRs merged · bug fixed after my repro · PRs in review</sub></td>
</tr>
</table>

- **Shipped:** owned both mobile apps of DiarchGo, a live quick-commerce delivery service. Rebuilt the customer app from scratch and released it.
- **Proven in public:** fixes merged into rnmapbox/maps, uniwind, nitro-ui and react-native-keyboard-controller, each starting from a reproduction.
- **Next step:** [email me](mailto:jaydeepagravat94583@gmail.com) or see the apps on the [portfolio](https://jaydeep-agravat-portfolio.vercel.app/).

---

### What I shipped

#### DiarchGo · customer and rider apps · React Native Developer at Diarch Group · Jun 2026 – Oct 2026 · Remote

DiarchGo is a live quick-commerce delivery service with 50K+ downloads, fulfilling orders every day from its own network of dark stores. I owned both of its mobile apps, on Android and iOS, as the only mobile engineer.

| What I did | Before | After |
| --- | ---: | ---: |
| Smooth product lists: JS blocking time | 7.7 s | **0.3 s** |
| Smooth product lists: dropped frames | 20.8% | **6.1%** |
| Re-renders per product card | 86 | **0** |
| Google Maps bill, both apps, per month | ₹80K | **₹25K** |
| Inline styles after the rebuild | 1,861 | **4** |
| Bundled images and assets | 10.3 MB | **1.3 MB** |

<sub>List numbers: measured on the Order Again screen on an iPhone simulator, identical eight-swipe runs. Asset size is against the old app.</sub>

- **Rebuilt and launched the customer app:** 50+ screens in React Native 0.86 (New Architecture, Hermes) and strict TypeScript, with TanStack Query, Zustand and a design system with light and dark themes.
- **Owned every release:** 11 store releases in four months. Hotfixed a cart-screen crash in the older app and released the fix the same day.
- **Built the first CI/CD pipeline:** GitHub Actions and Fastlane build, sign and ship to Play Store testing or TestFlight, plus over-the-air updates with Stallion.
- **Payments and tracking:** Razorpay with payments verified on the server, and live rider location over socket.io. Fixed a bug that showed successful payments as failed.

Customer app: [Play Store](https://play.google.com/store/apps/details?id=com.diarchgouser) · [App Store](https://apps.apple.com/us/app/diarchgo-groceries-more/id6753003161) &nbsp;|&nbsp; Rider app: [Play Store](https://play.google.com/store/apps/details?id=com.diarchgopartner) · [App Store](https://apps.apple.com/in/app/diarchgo-delivery-partner/id6753061829)

<details>
<summary><b>Before that: 22 client apps at SilverSky Technology</b> · Sep 2024 – May 2026 · Ahmedabad</summary>
<br>

Mobile app agency. I worked on 22 React Native apps for clients; 15 are live, including apps with 100K+ and 50K+ downloads.

- **Bizzmatch** (business networking, 10K+ downloads): made the app ~20% smaller, built live face verification for profile photos (Vision Camera, ML Kit), added 6 languages including right-to-left Arabic.
- **Eaziquote** (quotes and invoices for UK tradespeople): owned the mobile app end to end; added paid subscriptions (RevenueCat), push notifications with deep links, and crash reporting (Firebase Crashlytics).
- **React Native upgrades on three live apps:** Ahir Matrimonial (0.73 to 0.84, 50K+ downloads), 5 Keys Communication (0.68 to 0.81) and NoblCard (0.72 to 0.75).
- **Two apps approved after four store rejections,** by adding a guest mode that keeps the user's data after sign-up, switching to the Android Photo Picker, and adding search, bookmarks and medical sources.

</details>

---

### Proof from open source

When a library breaks, I read its source and fix it there. Every item below started from a reproduction.

#### Merged

| Library | What changed | Result |
| --- | --- | --- |
| [rnmapbox/maps #4450](https://github.com/rnmapbox/maps/pull/4450) | On iOS, `<Images>` downloaded every image again whenever the list changed. Now only new or changed images are downloaded. Merged one day after I opened it. | **60 → 30** requests on first load, **32 → 1** to add an image, **~24 s → instant** refill after panning away. <sub>Measured by the maintainer during review.</sub> |
| [uniwind #764](https://github.com/uni-stack/uniwind/pull/764) | One `data-[…]` variant made uniwind re-parse a component's styles on every render. Cached by the data props each rule reads, then reworked to the simpler design the maintainer preferred. | **12.8 → 8.6 ms** per render, **400 → 0** re-parses per render. <sub>My measurement on the PR's first version, before the review changes.</sub> |
| [nitro-ui #908](https://github.com/margelo/nitro-ui/pull/908) | `clearTimeout`, `clearInterval` and `cancelAnimationFrame` threw on an `undefined` ID, which common React cleanup code passes. Now they do nothing. | **Merged the same day**, narrowed to `undefined` only as the maintainer asked. |
| [react-native-keyboard-controller #1748](https://github.com/kirillzyusko/react-native-keyboard-controller/pull/1748) | CI kept running on commits that had already been replaced. A new push now cancels only the outdated run. | An estimated **295 runner-minutes** wasted in the last 300 PR runs. <sub>An estimate of past waste; the saving since the fix isn't measured.</sub> |

> *"Thanks, this looks good."* · [mfazekas](https://github.com/mfazekas), rnmapbox/maps maintainer, approving with the numbers above

#### Fixed after my repro

[react-native-true-sheet #1004](https://github.com/lodev09/react-native-true-sheet/issues/1004): the `ReanimatedTrueSheet` Jest mock dropped the `background` prop. I sent a [repro repo](https://github.com/JaydeepAgravat/true-sheet-repro-1004) on the published 4.0.1 with two tests, one passing and one failing. The maintainer shipped the fix the same day.

#### In review

| Pull request | What it does |
| --- | --- |
| [nitro-ui #940](https://github.com/margelo/nitro-ui/pull/940) | A NitroUI app with a local module now bundles inside a monorepo: a one-line fix in the starter's `tsconfig.json`. |
| [react-native-enriched-html #858](https://github.com/software-mansion/react-native-enriched-html/pull/858) | A `removeInvalidMentionContent` prop that removes the whole mention when an edit changes its text, on iOS, Android and web. The team accepted the proposal; an Android review is next. |
| [react-native-screens #5306](https://github.com/software-mansion/react-native-screens/pull/5306) | The Android stack header stops growing by a display cutout at the bottom of the screen (96 px on my emulator, not yet reviewed). |
| [Re.Pack #1532](https://github.com/callstack/repack/pull/1532) | Source maps respect `output.devtoolModuleFilenameTemplate`, so you choose the paths in `sources`. |
| [react-native-audio-api #1488](https://github.com/software-mansion/react-native-audio-api/pull/1488) | Lets Android apps observe recording interruptions without audio focus, as a plain toggle, as the maintainer asked. |

---

### How I work

**Reproduce** before any fix · **Measure** before and after on the same setup · **Keep it small**, the fix the maintainer wants · **Make review easy**, with steps to re-run my numbers.

<sub><b>Stack:</b> React Native (New Architecture, Hermes) · TypeScript · TanStack Query · Zustand · Reanimated · FlashList · Kotlin native modules · GitHub Actions · Fastlane · OTA updates (Stallion) · Razorpay · RevenueCat · Firebase</sub>

---

<h3 align="center">Hiring a React Native engineer?</h3>

<p align="center">
  I'm open to remote roles or relocation.<br>
  <a href="mailto:jaydeepagravat94583@gmail.com"><b>jaydeepagravat94583@gmail.com</b></a><br>
  <a href="https://jaydeep-agravat-portfolio.vercel.app/">Portfolio with apps and screenshots</a> ·
  <a href="https://www.linkedin.com/in/jaydeep-agravat-0951aa334/">LinkedIn</a> ·
  <a href="https://x.com/AgravatJay71291">X</a>
</p>
