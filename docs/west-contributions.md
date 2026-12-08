# WEST contributions

WEST is a collaborative Android music client. I contribute as a developer, designer, and maintainer, working with [Aaryan](https://github.com/iaaryans) and other contributors. The [upstream repository](https://github.com/iaaryans/WEST) hosts the project and its releases. My [development fork](https://github.com/adarsh01-cyber/WEST) hosts development branches and fork documentation. The upstream [license](https://github.com/iaaryans/WEST/blob/main/LICENSE) and project credits describe the inherited project.

## Engineering contributions

The entries group related changes by outcome. A pull request credits the submission and integration. An authored commit credits the changes recorded in that commit.

| Area | Contribution | Attribution and evidence |
| --- | --- | --- |
| Spotify import and listening data | Added playlist import and track matching, Room schema migration, playback-session tracking, listening charts, calendar, top tracks and artists, Wrapped, share cards, and regression tests. Later redesigned the import flow. | Authored implementation and follow-up. [#1](https://github.com/iaaryans/WEST/pull/1), [#16](https://github.com/iaaryans/WEST/pull/16), [#27](https://github.com/iaaryans/WEST/pull/27) |
| Home, Intelligence, and Moodspace | Added or improved shelf preferences and ordering, feed storage and rendering, recommendation surfaces, Top Picks search entry, Home playback shortcuts, startup and foreground return behavior, themed artwork blur, and Home layout. Improved persistent mood artwork caching, shared request keys, visible-item priority, and bounded prefetch. | Merged contributions and maintenance. [#2](https://github.com/iaaryans/WEST/pull/2), [#4](https://github.com/iaaryans/WEST/pull/4), [#10](https://github.com/iaaryans/WEST/pull/10), [#14](https://github.com/iaaryans/WEST/pull/14), [#15](https://github.com/iaaryans/WEST/pull/15), [#34](https://github.com/iaaryans/WEST/pull/34) |
| Search and voice | Consolidated online and local search into one query and search bar, added microphone accessibility and direct speech results, improved grouped filters, history and pin controls, and added contextual clipboard suggestions. Updated regression tests for history and typo-tolerant search. | Authored improvements to existing search and voice features. [#14](https://github.com/iaaryans/WEST/pull/14), [#15](https://github.com/iaaryans/WEST/pull/15), [#34](https://github.com/iaaryans/WEST/pull/34) |
| Navigation and visual design | Implemented sliding and floating capsule navigation, transplanted shared translucent treatments to the floating player and browsing surfaces, restored direct Settings and Insights access, and revised the mini-player placement and WEST Signature appearance. | Authored design and implementation; integration was collaborative. [#12](https://github.com/iaaryans/WEST/pull/12), [#13](https://github.com/iaaryans/WEST/pull/13), [#28](https://github.com/iaaryans/WEST/pull/28), [#34](https://github.com/iaaryans/WEST/pull/34) |
| Insights and Wrapped | Updated Wrapped branding, calendars, ranking screens and artwork recovery, draggable navigation, and year-preview stories. Consolidated Insights into Overview, Top Charts, and Activity and moved listening history into Insights. Fixed Compose compilation and lint findings in Wrapped. | Authored design, implementation, and fixes. [#5](https://github.com/iaaryans/WEST/pull/5), [#16](https://github.com/iaaryans/WEST/pull/16), [#27](https://github.com/iaaryans/WEST/pull/27), [#34](https://github.com/iaaryans/WEST/pull/34) |
| Onboarding, Settings, and Library | Simplified onboarding, redesigned the settings dashboard and appearance previews, added cache usage controls, removed the adaptive launcher icon border, redesigned Library actions and category tabs, and fixed Library search lint. Refined Timed Mix and internal media detail screens. | Authored design, implementation, and fixes. [#16](https://github.com/iaaryans/WEST/pull/16), [#17](https://github.com/iaaryans/WEST/pull/17), [#18](https://github.com/iaaryans/WEST/pull/18), [#19](https://github.com/iaaryans/WEST/pull/19), [#20](https://github.com/iaaryans/WEST/pull/20), [#26](https://github.com/iaaryans/WEST/pull/26), [#27](https://github.com/iaaryans/WEST/pull/27) |
| Sharing and app links | Built branded song and playlist cards, portable playlist export and import, link routing and confirmation, short-link and website fallback integration, and tests for playlist order, metadata, and private IDs. | Authored implementation and tests. [#9](https://github.com/iaaryans/WEST/pull/9), [#14](https://github.com/iaaryans/WEST/pull/14), [#19](https://github.com/iaaryans/WEST/pull/19) |
| Listen Together | Added room playback and the initial party backend, then improved joining, copy-and-paste invitations, participant state, shared queues, host-only autoplay, reconnects, clock sampling, command reconciliation, drift handling, coordinated starts, and queue restoration. Refined room controls, player status, screen-off transitions, and bounded buffering recovery. | Authored implementation and maintenance within a collaborative app. [#20](https://github.com/iaaryans/WEST/pull/20), [#21](https://github.com/iaaryans/WEST/pull/21), [#22](https://github.com/iaaryans/WEST/pull/22), [#23](https://github.com/iaaryans/WEST/pull/23), [#24](https://github.com/iaaryans/WEST/pull/24), [#25](https://github.com/iaaryans/WEST/pull/25), [#26](https://github.com/iaaryans/WEST/pull/26) |
| Cloudflare and Together 2.0 | Integrated the optional Cloudflare gateway with Render fallback, built a Durable Objects staging path and migration contract, then integrated versioned room state with the Android player. Contributed invitation, recovery, host migration, compatibility, runtime and emulator coverage, and production-candidate UI cleanup. | Authored integration and tests. [#30](https://github.com/iaaryans/WEST/pull/30), [#32](https://github.com/iaaryans/WEST/pull/32), [runtime coverage](https://github.com/iaaryans/WEST/commit/afaa7d3) |
| Playback, ranking, and storage | Improved Immersive artwork, Now Playing controls, library and player handoff, Smart Queue context and modes, filtering of alternate versions, release-generation cache presets, network request budgeting, and connection diagnostics. Restored catalog API coverage and tuned bounded Together warm-up. | Authored improvements and maintenance on existing playback and recommendation systems. [#7](https://github.com/iaaryans/WEST/pull/7), [#25](https://github.com/iaaryans/WEST/pull/25), [#26](https://github.com/iaaryans/WEST/pull/26), [#27](https://github.com/iaaryans/WEST/pull/27), [#28](https://github.com/iaaryans/WEST/pull/28), [#29](https://github.com/iaaryans/WEST/pull/29), [#31](https://github.com/iaaryans/WEST/pull/31) |
| Audio Studio | Added optional stereo DSP, profiles, original-audio bypass, native audio capability controls, player shortcut, PCM-reactive Sonic Aura, attenuation-only normalization, and local GraphicEQ profile preview and slots. Added tests for audio-quality and prefetch planning, which remained separate from active playback. | Authored implementation and design. [#34](https://github.com/iaaryans/WEST/pull/34), [planning and profile tests](https://github.com/iaaryans/WEST/commit/4748bca) |
| Updater, security, and releases | Improved GitHub release selection, deferred updates, notifications, pending-download indicator, version validation, and feature-only release notes. Added APK digest and signing-certificate validation, privacy defaults, and regression coverage. Maintained version and changelog updates, Android build checks, and release documentation. | Authored updates and maintenance on a collaborative release system. [#6](https://github.com/iaaryans/WEST/pull/6), [#10](https://github.com/iaaryans/WEST/pull/10), [#12](https://github.com/iaaryans/WEST/pull/12), [#16](https://github.com/iaaryans/WEST/pull/16), [#29](https://github.com/iaaryans/WEST/pull/29), [#31](https://github.com/iaaryans/WEST/pull/31), [#34](https://github.com/iaaryans/WEST/pull/34) |
| Engineering maintenance | Updated Android SDK configuration, separated optional instrumentation tests from routine CI, retained upstream signing configuration, addressed Media3 and Compose lint issues, added backend and gateway checks, and documented fork purpose and release links. | Authored fixes and documentation. [#2](https://github.com/iaaryans/WEST/pull/2), [#4](https://github.com/iaaryans/WEST/pull/4), [#6](https://github.com/iaaryans/WEST/pull/6), [#25](https://github.com/iaaryans/WEST/pull/25), [#34](https://github.com/iaaryans/WEST/pull/34), [fork documentation](https://github.com/adarsh01-cyber/WEST/commit/54e5afd) |

## Attribution boundaries

Aaryan authored the upstream self-update feature integration, signed-build workflow, earlier documentation refreshes, and v0.5.29 maintenance documentation. I contributed later updater behavior and verification and worked with the existing release pipeline. See [#3](https://github.com/iaaryans/WEST/pull/3), [#8](https://github.com/iaaryans/WEST/pull/8), [#11](https://github.com/iaaryans/WEST/pull/11), and [#33](https://github.com/iaaryans/WEST/pull/33).

The project builds on inherited playback, browsing, and library components. This record credits changes evidenced in Git. Early feature conception, informal design discussions, independent device testing, and changes without identifiable authorship remain unverified. The v0.5.30 pull request records fork CI coverage and flags physical-device validation as pending at submission.

## Commit and pull request evidence

The November–December 2026 history spans both repositories. The index groups authored changes by the first upstream merge that makes each commit reachable. Each branch or tag contributes unique commits by SHA. Repeated patch subjects are grouped under their shared outcome. A fork or branch entry shows where a commit was observed.

The index links 221 unique authored non-merge commits. 218 are reachable from upstream main. See the [upstream pull request list](https://github.com/iaaryans/WEST/pulls?q=is%3Apr+author%3Aadarsh01-cyber) for review and merge status.

<details>
<summary>PR #1 · 1 authored commits</summary>

[Pull request #1](https://github.com/iaaryans/WEST/pull/1)

- Add Spotify import and listening statistics · [`26fc50d`](https://github.com/iaaryans/WEST/commit/26fc50d28ca2ea643e01a974791ac63bff88299c)

</details>

<details>
<summary>PR #2 · 8 authored commits</summary>

[Pull request #2](https://github.com/iaaryans/WEST/pull/2)

- Fix CI Android SDK setup for deprecated tools package · [`6299fba`](https://github.com/iaaryans/WEST/commit/6299fba7cd1a168bb37fc0dd3130a950d5c7f10c)
- Make emulator instrumentation tests manual-only in WEST CI · [`0f12f3d`](https://github.com/iaaryans/WEST/commit/0f12f3d2819e01c35a037be01742e15b45ea095e)
- Align WEST README with current features, CI and release boundaries · [`c009320`](https://github.com/iaaryans/WEST/commit/c0093205c380cfaa02135b3b3c0df5929e615c5c)
- Show current WEST logo in README with light and dark themes · [`f4248be`](https://github.com/iaaryans/WEST/commit/f4248be5ae80428aff49cfee8fe341b1abd3b8b2)
- Remove optional reference wording from PERFORMANCE-3-VALIDATION.md · [`417435c`](https://github.com/iaaryans/WEST/commit/417435c19d7325b8f1be5377f482c152929c6185)
- Remove optional reference wording from PERFORMANCE-CHANGELOG.txt · [`9e5733a`](https://github.com/iaaryans/WEST/commit/9e5733aba982a5a20e5b60fd5bf58d3bc4d4ffbd)
- Remove optional reference wording from IntelligenceSection.kt · [`5a92467`](https://github.com/iaaryans/WEST/commit/5a92467c1470e5a278b27833732fc422b0f1a299)
- Remove optional reference wording from QuickPicks.kt · [`ba4d7c6`](https://github.com/iaaryans/WEST/commit/ba4d7c69f2dbef7be8891406b1fff4f9ac5b0595)

</details>

<details>
<summary>PR #4 · 2 authored commits</summary>

[Pull request #4](https://github.com/iaaryans/WEST/pull/4)

- WEST v0.5.4 - Home Fluid 6.0 performance optimization and secure release configuration · [`4c85c1d`](https://github.com/iaaryans/WEST/commit/4c85c1dc0acb0583dfcc27bc0398d1b4bbb2d904)
- Preserve upstream signing and CI configuration · [`ba95213`](https://github.com/iaaryans/WEST/commit/ba95213658145649037da210dff2099d62ef690f)

</details>

<details>
<summary>PR #5 · 1 authored commits</summary>

[Pull request #5](https://github.com/iaaryans/WEST/pull/5)

- Replace WEST Wrapped text with official logo and bump version to 0.5.5 · [`8fcb1ca`](https://github.com/iaaryans/WEST/commit/8fcb1cacd1e58fb07f7b8f79c02a11a0558b0d2e)

</details>

<details>
<summary>PR #6 · 23 authored commits</summary>

[Pull request #6](https://github.com/iaaryans/WEST/pull/6)

- Add WestVersion.kt · [`95859cf`](https://github.com/iaaryans/WEST/commit/95859cf8cdf0c85fa928f0467283a01f6c313478)
- Add WestVersionTest.kt · [`61c4afb`](https://github.com/iaaryans/WEST/commit/61c4afbdc5fd0e322af09630560ea92ffa9fe7f0)
- Improve updater: AppUpdateManager.kt · [`0bc2249`](https://github.com/iaaryans/WEST/commit/0bc2249ad510aa7884c0fdf564f2add190e51dab)
- Improve updater: MainActivity.kt · [`0250a24`](https://github.com/iaaryans/WEST/commit/0250a24689306d6dca19571a975984e923bc2792)
- Improve updater: About.kt · [`d0ebcc3`](https://github.com/iaaryans/WEST/commit/d0ebcc3a614792463edefff0d0d32e0c674ca5c0)
- Improve updater: UpdatePromptSheet.kt · [`0a7ebf6`](https://github.com/iaaryans/WEST/commit/0a7ebf6edae90f18d49a12feadb3144e0e1b862a)
- Improve updater: GitHubReleaseClient.kt · [`a8b4d3e`](https://github.com/iaaryans/WEST/commit/a8b4d3e473e5a2967c64df046cc4a12566ade65a)
- Add periodic background update notifications · [`f982227`](https://github.com/iaaryans/WEST/commit/f982227b0ee9ac52cee108ad0d5752bbc7cf840a)
- Improve updater: OtherSettings.kt · [`44ed5a2`](https://github.com/iaaryans/WEST/commit/44ed5a29db76e69cbd8642c8eec0e1b7ad616291)
- Improve updater: MainApplication.kt · [`18f1b27`](https://github.com/iaaryans/WEST/commit/18f1b27d9d45404dc9c58a09c690f8a56e9c392c)
- Improve updater: build.gradle.kts · [`c3e97f7`](https://github.com/iaaryans/WEST/commit/c3e97f796e18a88dc905fe962c6b5044cd1f2fcd)
- Opt into Media3 unstable APIs explicitly without disabling lint · [`40487cc`](https://github.com/iaaryans/WEST/commit/40487cca5d861f9f8f3126c8f0a3b813eb69c01d)
- Make Compose remember return types explicit in HomeFreshDiscoveries.kt · [`ea0a942`](https://github.com/iaaryans/WEST/commit/ea0a942b560ae75adef1746f7c7786dc48840acc)
- Make Compose remember return types explicit in HomeSongRow.kt · [`44e87f3`](https://github.com/iaaryans/WEST/commit/44e87f31732839f7cf9759295cc73f76b336fdc0)
- Make Compose remember return types explicit in IntelligenceSection.kt · [`7a1162a`](https://github.com/iaaryans/WEST/commit/7a1162a850bc073e7d0aa856a029af0792139d4d)
- Make Compose remember return types explicit in MoodspaceScreen.kt · [`5ff48f6`](https://github.com/iaaryans/WEST/commit/5ff48f65bbc2e3cc615357a8d95fd394d7552ebb)
- Make Compose remember return types explicit in MusicBars.kt · [`83c10ad`](https://github.com/iaaryans/WEST/commit/83c10ad967ce3796a184d6b871f9ea5b47bcd7c7)
- Make Compose remember return types explicit in OtherSettings.kt · [`d3f5096`](https://github.com/iaaryans/WEST/commit/d3f50967308813c0caa2155695a00785974e6d13)
- Make Compose remember return types explicit in QuickPicks.kt · [`0c8ea7b`](https://github.com/iaaryans/WEST/commit/0c8ea7bb68e4a0cc58abd29151a9a8986018dfc9)
- Make Compose remember return types explicit in TasteDiscoverySection.kt · [`46076b0`](https://github.com/iaaryans/WEST/commit/46076b0a1e0471cc0538831363fac3bb61a5ad03)
- Make Compose remember return types explicit in WestWrappedScreen.kt · [`05676e0`](https://github.com/iaaryans/WEST/commit/05676e0a42068cbd2921c95555f3101b82c4f8ef)
- Fix remaining false-positive Compose remember lint diagnostic in Moodspace · [`c8e30e3`](https://github.com/iaaryans/WEST/commit/c8e30e362655433dbb772d0de817510198067c99)
- Update WEST README for v0.5.6 updater, Wrapped branding and verified CI · [`fd32cf6`](https://github.com/iaaryans/WEST/commit/fd32cf6884a2bd2ccb2e43530aeb5042bb3b4887)

</details>

<details>
<summary>PR #7 · 7 authored commits</summary>

[Pull request #7](https://github.com/iaaryans/WEST/pull/7)

- Apply Immersive HD artwork fix on merged v0.5.6 base · [`e65afc2`](https://github.com/iaaryans/WEST/commit/e65afc2ae12124ca42eb2bbf4ae7595b9b9e2f8d)
- Bump WEST release candidate to v0.5.7 (23) · [`a18cf87`](https://github.com/iaaryans/WEST/commit/a18cf8784ef7b9d09d65ebbd2e04a5df17d5e2e4)
- Document WEST v0.5.7 Immersive HD and preserve updater history · [`cb71e78`](https://github.com/iaaryans/WEST/commit/cb71e7811bab5f7b62473ed05d18e8a314a499b1)
- Add local playlist sharing with safe track links and large-list attachment fallback · [`9433791`](https://github.com/iaaryans/WEST/commit/9433791ee7772f675e860949a30701f883f720c2)
- Test local playlist share formatting and private ID handling · [`514a331`](https://github.com/iaaryans/WEST/commit/514a33144b17409b71fc988d5da1d213aa5505cc)
- Expose Share playlist action in the local playlist menu · [`7087fef`](https://github.com/iaaryans/WEST/commit/7087fef301e81b3ba390f638ae0acdc9decd841e)
- Document local playlist sharing in v0.5.7 · [`c4ff7fc`](https://github.com/iaaryans/WEST/commit/c4ff7fc511039e0cce82f4cd58e13bf7321a1c4f)

</details>

<details>
<summary>PR #9 · 5 authored commits</summary>

[Pull request #9](https://github.com/iaaryans/WEST/pull/9)

- Render mandatory branded song share image with public link · [`7f41485`](https://github.com/iaaryans/WEST/commit/7f414856f3eb51345a50e9cce21b3be22203ad8d)
- Test song sharing links captions and metadata · [`860daa4`](https://github.com/iaaryans/WEST/commit/860daa493c4d10305b9b5f1533121d4d3d16ad9a)
- Always share songs as a card plus link with no text-only option · [`2d1dacd`](https://github.com/iaaryans/WEST/commit/2d1dacddf272799df22f500b8a3c94c5c8e24cc1)
- Bump WEST song sharing update to v0.5.8 (24) · [`37fc6bf`](https://github.com/iaaryans/WEST/commit/37fc6bff4d6a7fc0954f8365879dfaea4b89484f)
- Document mandatory song cards and v0.5.8 · [`99f9fb7`](https://github.com/iaaryans/WEST/commit/99f9fb722fcc89779056d2d5df97fa3a9ef98d2c)

</details>

<details>
<summary>PR #10 · 3 authored commits</summary>

[Pull request #10](https://github.com/iaaryans/WEST/pull/10)

- Default to Dynamic theme and simplify Home recommendation rows · [`92f125c`](https://github.com/iaaryans/WEST/commit/92f125c3fb9af6dc8bacad366f46c2f602f75bf9)
- Fix repeated update prompts with v0.5.10 and APK version validation · [`a6bd751`](https://github.com/iaaryans/WEST/commit/a6bd751882628888965a81c855cc76af6a5b4b4a)
- Replace Home playback text with accessible play and pause icons · [`4489193`](https://github.com/iaaryans/WEST/commit/4489193caede8c26121d948f0150927ed89165af)

</details>

<details>
<summary>PR #12 · 7 authored commits</summary>

[Pull request #12](https://github.com/iaaryans/WEST/pull/12)

- Add draggable sliding selection capsule to bottom navigation · [`2c52b74`](https://github.com/iaaryans/WEST/commit/2c52b74ae08397c53e7442728890786f35304a93)
- Persist deferred update tags and expose pending update state · [`a156e4d`](https://github.com/iaaryans/WEST/commit/a156e4db8347d6694689d5c5ea78249837b45bce)
- Simplify update prompt to release feature bullets and download action · [`9792ec0`](https://github.com/iaaryans/WEST/commit/9792ec01ee1156c1b1392c3c6dbb3e666b8cdf6d)
- Add Home overflow menu and pending update download indicator · [`24d69b2`](https://github.com/iaaryans/WEST/commit/24d69b2388bfb6f1ec00ffdb77a97d10751d0b43)
- Support direct settings section entry · [`ccd4454`](https://github.com/iaaryans/WEST/commit/ccd445491b868e5dbe87ee92c9f1fc6fc36f75f3)
- Wire quick access appearance and about destinations · [`0333d48`](https://github.com/iaaryans/WEST/commit/0333d48344e7e2e7af3bb291210ac9e73744636b)
- Fix UI compilation using Foundation popup and Canvas progress · [`c0b781c`](https://github.com/iaaryans/WEST/commit/c0b781cc2682a0ba23d7eac2a6199d5d5d6c9933)

</details>

<details>
<summary>PR #13 · 11 authored commits</summary>

[Pull request #13](https://github.com/iaaryans/WEST/pull/13)

- Add accessible microphone vector for unified search · [`9f77935`](https://github.com/iaaryans/WEST/commit/9f77935a4f400081ea46fb974578cfc6caf4d592)
- Allow unified search to reuse existing online and local preview without duplicate header · [`18e6c82`](https://github.com/iaaryans/WEST/commit/18e6c827bf7d21f03e296a28453920dbc63e60fc)
- Share the main search query with advanced music filtering · [`6fa88c0`](https://github.com/iaaryans/WEST/commit/6fa88c07551f6c24e3dfd82e094f71844313ca71)
- Unify search into one bar with voice, clear, filter and listening history controls · [`1bbcb3e`](https://github.com/iaaryans/WEST/commit/1bbcb3e0aa10d6eb3ae3d92f156d04284cb06d78)
- Define shared lightweight translucent glass surfaces · [`7e6fbf8`](https://github.com/iaaryans/WEST/commit/7e6fbf8e9d6474580fc4b049ab58013d87da5d3d)
- Refine floating mini player with lightweight glass gradient · [`6ed477c`](https://github.com/iaaryans/WEST/commit/6ed477cbd362a51e67321d2add86de8c70533d44)
- Apply shared translucent styling to BrowseChrome.kt · [`ce3f465`](https://github.com/iaaryans/WEST/commit/ce3f465712fc57aff21663527009e33f5331a044)
- Apply shared translucent styling to QuickPicks.kt · [`d103b86`](https://github.com/iaaryans/WEST/commit/d103b865571001a8152f5c18bc75dcd2ef4fa86f)
- Apply shared translucent styling to SearchScreen.kt · [`bd4f920`](https://github.com/iaaryans/WEST/commit/bd4f9201b1944c84a22921d3e60e18583d4a76f2)
- Apply shared translucent styling to Menu.kt · [`add57b1`](https://github.com/iaaryans/WEST/commit/add57b1a59da81e4060f745424d7d4f206d74ee6)
- Apply shared translucent styling to MoodspaceScreen.kt · [`1353313`](https://github.com/iaaryans/WEST/commit/1353313a073d1e1b6fa5621316591c74c4d5391d)

</details>

<details>
<summary>PR #14 · 39 authored commits</summary>

[Pull request #14](https://github.com/iaaryans/WEST/pull/14)

- Simplify WEST Voice and deliver final speech automatically · [`ad60531`](https://github.com/iaaryans/WEST/commit/ad60531bf0cbd722b28aea5642b849dbbc0ebc86)
- Populate unified search field from voice and show live previews · [`0bd689f`](https://github.com/iaaryans/WEST/commit/0bd689f4d08fd4d5008e641809a0193716feedfa)
- Prepare WEST v0.5.11 development version · [`e54b3b4`](https://github.com/iaaryans/WEST/commit/e54b3b43c799cd63c40bb4c614573c6c50000b63)
- Render shared artwork blur behind all four WEST browsing tabs · [`e3d9fc8`](https://github.com/iaaryans/WEST/commit/e3d9fc8ad15755c32d054729787e94e1a9b2f939)
- Reveal shared blurred backdrop in QuickPicks · [`e974044`](https://github.com/iaaryans/WEST/commit/e974044b0db1fc1d260cdbdebde35a5fdff80300)
- Reveal shared blurred backdrop in MoodspaceScreen · [`c062170`](https://github.com/iaaryans/WEST/commit/c062170c8e8361fc184785542287b31311c52148)
- Reveal shared blurred backdrop in HomePlaylists · [`f2b54cb`](https://github.com/iaaryans/WEST/commit/f2b54cb964296d4c9c50b258dc7dc0dba0dc57f7)
- Reveal shared blurred backdrop in HomeSongs · [`42c0a90`](https://github.com/iaaryans/WEST/commit/42c0a90944ba522a922f20462ae609943a758929)
- Reveal shared blurred backdrop in HomeArtists · [`797e41c`](https://github.com/iaaryans/WEST/commit/797e41ca0d37957a3cbee15f7a2c8994d1c125e6)
- Reveal shared blurred backdrop in HomeAlbums · [`e3b3757`](https://github.com/iaaryans/WEST/commit/e3b3757803260655fcd70f2419dfb946f95068b8)
- Reduce glass surface opacity for floating navigation and mini player · [`ff8de08`](https://github.com/iaaryans/WEST/commit/ff8de0840081fbd1516c036e17ca0c9271f35b6a)
- Restore direct Settings gear while retaining persistent update indicator · [`07c70ef`](https://github.com/iaaryans/WEST/commit/07c70ef79d46ba0c97fb41849bba2cf54d1c818f)
- Add dedicated listening insights chart icon · [`7c2a767`](https://github.com/iaaryans/WEST/commit/7c2a7679782ccbf4d7e08896fd3f34d933c8a7ff)
- Restore direct Listening Insights access beside Settings gear · [`4d0f69d`](https://github.com/iaaryans/WEST/commit/4d0f69d4e41e9ec077cbdfcb9ec8e20ba3ad9819)
- Redesign Top Picks with illustrated stations and portrait recommendations · [`7eaa8b4`](https://github.com/iaaryans/WEST/commit/7eaa8b4da39d998092ebc08ee82cb20a68cccfbc)
- Connect Top Picks Energy card to music search · [`717077b`](https://github.com/iaaryans/WEST/commit/717077bf051097c06af1ce4c5381db2f43502377)
- Start WEST at Home instead of restoring last browsing tab on launch · [`04434bd`](https://github.com/iaaryans/WEST/commit/04434bd38c9c3ca1ebd8b70d5f277dbed0a085aa)
- Reset browsing navigation to Home on foreground re-entry without resetting playback · [`30841e5`](https://github.com/iaaryans/WEST/commit/30841e5b331d8641a043d60a6a2d3dc9da80d0aa)
- Declutter WEST Home headings, card labels and playing status · [`76658d1`](https://github.com/iaaryans/WEST/commit/76658d1e26fcaf4867427d4f718ce30a0887091c)
- Simplify Home section titles and align UI regression expectations · [`bfdda8b`](https://github.com/iaaryans/WEST/commit/bfdda8b3f4ebfb5c5b334ec1bc103936024e6041), [`ee5c475`](https://github.com/iaaryans/WEST/commit/ee5c475014f29b020db7d90b526fdceddd7cbb14), [`2ca8efb`](https://github.com/iaaryans/WEST/commit/2ca8efb6fb1702eac6cca8ab9fb19505444b9471), [`1251183`](https://github.com/iaaryans/WEST/commit/1251183e4762f3abba182090c48793eef5512bf3), [`0bbbfb5`](https://github.com/iaaryans/WEST/commit/0bbbfb5473adc9b4bbf371691aa84852fb7acb7d)
- Share complete portable WEST playlist files instead of plain text · [`27302f1`](https://github.com/iaaryans/WEST/commit/27302f1a69add64a9e3c1061539bb4b9c8e89733)
- Add portable playlist import to Library · [`44045d1`](https://github.com/iaaryans/WEST/commit/44045d18bd7875f847a9ae63cb6becc5e06a0751)
- Test portable playlist round trip, order and privacy · [`303d535`](https://github.com/iaaryans/WEST/commit/303d5352d43b7c2fba23643ad2c3262e3ae90e2a)
- Use WEST website links and reusable branded share card renderer · [`bc5ccda`](https://github.com/iaaryans/WEST/commit/bc5ccdaab1eb592f4bcb01ac5d939e3b7f4784e8)
- Share branded playlist artwork cards and compact WEST playlist links with file fallback · [`0c44ef6`](https://github.com/iaaryans/WEST/commit/0c44ef613971874a4068d5479132b8600462b8ff)
- Handle WEST song and playlist share links with import confirmation · [`30d267e`](https://github.com/iaaryans/WEST/commit/30d267ed33c0e0a0d4542790f1760be9eea9ce5c)
- Register WEST HTTPS App Links and native share fallback · [`2eae31e`](https://github.com/iaaryans/WEST/commit/2eae31e6b94b4c51ce25b65d5305e2a28c5f4899)
- Update song share link regression tests for WEST branding · [`31c815d`](https://github.com/iaaryans/WEST/commit/31c815d19c098d9951e22c69e3445fb13e1f0c10)
- Replace cramped advanced filters with scrollable grouped filter dialog and direct selection · [`25bdc98`](https://github.com/iaaryans/WEST/commit/25bdc9865918d06916fd525baf8579ee2b8f462a)
- Persist Moodspace catalog and artwork URLs; deduplicate and bound background prefetch · [`bd43bd5`](https://github.com/iaaryans/WEST/commit/bd43bd5a87f934d1c763dfa1a50e9cb5be0218a2)
- Reuse identical Coil request keys for prefetched and rendered artwork · [`66322a4`](https://github.com/iaaryans/WEST/commit/66322a4b38ba49fb64e554002e71a2ee4fdbb66b)
- Restore persistent mood artwork cache when WEST starts · [`1a1c61d`](https://github.com/iaaryans/WEST/commit/1a1c61dccdfea762af1573178d2a30e6c3b3b548)
- Apply artwork request budget after skipping cached cards · [`d9166ac`](https://github.com/iaaryans/WEST/commit/d9166acd8baa7c5846da8605e4521b857777554e)
- Resolve visible Moodspace artwork immediately without cancelling downloads on scroll · [`51c071e`](https://github.com/iaaryans/WEST/commit/51c071e80265f168f6d10cbad6857181791a2330)
- Warm first Moodspace artwork batch while browsing Home · [`3b168bb`](https://github.com/iaaryans/WEST/commit/3b168bb78dc2dc920feb76cae71aee5e9a77fc35)

</details>

<details>
<summary>PR #15 · 6 authored commits</summary>

[Pull request #15](https://github.com/iaaryans/WEST/pull/15)

- Unify search shortcuts into one compact scrollable action strip · [`2fef51b`](https://github.com/iaaryans/WEST/commit/2fef51b70b8c3bb681eea391d39e783321d61bc8)
- Polish unified search actions with equal-width chips and compact icons · [`a369cea`](https://github.com/iaaryans/WEST/commit/a369cea6d8874874bc6877147398fbf7e6022efc)
- Use unified History, Pin and Paste strip below search field · [`dbe117b`](https://github.com/iaaryans/WEST/commit/dbe117b83612aac20f7bb36fe10e21ec03a827d2)
- Remove duplicate search shortcut row · [`c9611f7`](https://github.com/iaaryans/WEST/commit/c9611f71fad3208260269266edd1ff825215225d)
- Restore readable 95% opaque modal menu surfaces without changing browse glass · [`f40fe77`](https://github.com/iaaryans/WEST/commit/f40fe7794bd9944b30ab248e705c23057f6084ff)
- Balance modal scrim while retaining a clearly separated menu surface · [`8bc885f`](https://github.com/iaaryans/WEST/commit/8bc885f3a96cdbdf58ab96390de5624b499a82c7)

</details>

<details>
<summary>PR #16 · 23 authored commits</summary>

[Pull request #16](https://github.com/iaaryans/WEST/pull/16)

- Add shared compact Insights UI and bounded artwork recovery · [`59e51a1`](https://github.com/iaaryans/WEST/commit/59e51a17a065b18c3454c1740f2ee3057814fec1)
- Redesign overview hero chart, statistics, period chips and artist thumbnails · [`0b46d1a`](https://github.com/iaaryans/WEST/commit/0b46d1a0d9c51fcd649ae7aaec5cd1a34c3ca957)
- Redesign Songs Insights ranking with compact filters and artwork · [`fd4c3b9`](https://github.com/iaaryans/WEST/commit/fd4c3b9e0ede8988de89b728356c726d6c70fe91)
- Redesign Artists Insights ranking with compact filters and artwork · [`2567a26`](https://github.com/iaaryans/WEST/commit/2567a263d8b3436cafb8a2c78fbf200cad59bf7d)
- Redesign Albums Insights ranking with compact filters and artwork · [`750342f`](https://github.com/iaaryans/WEST/commit/750342ff6162f4e67aa1d36a0caae6ad569648e3)
- Refine calendar activity layout · [`139aac8`](https://github.com/iaaryans/WEST/commit/139aac827dafb63d4ce1bca2bbdca80b7ba24228)
- Refine Wrapped branding and ranked artwork · [`62e6244`](https://github.com/iaaryans/WEST/commit/62e62448e437b7325deb580600ad84038c722679)
- Polish Insights layout and guard artwork recovery attempts · [`0be4903`](https://github.com/iaaryans/WEST/commit/0be4903180bf13a6c82722fded0924186c002809), [`1701287`](https://github.com/iaaryans/WEST/commit/1701287f312cd8e03e18023c7d5cda542bcea824), [`a860acb`](https://github.com/iaaryans/WEST/commit/a860acb823738e2c20582c6d254d03ac2b528660), [`f055f19`](https://github.com/iaaryans/WEST/commit/f055f193e119bf3fd40e4be645acc769416798ad)
- Set WEST version 0.5.13 (code 28) · [`0839c72`](https://github.com/iaaryans/WEST/commit/0839c72753fd989e8fd1d499526412deea0bb7e5)
- Include approved Spotify Import redesign in WEST v0.5.13 · [`a5318a5`](https://github.com/iaaryans/WEST/commit/a5318a504abc463173e5eec6a2a157d5f9ffff1a)
- Simplify onboarding to four steps with official WEST branding and catalog artwork · [`6147ddc`](https://github.com/iaaryans/WEST/commit/6147ddc24c60b4b85d46155036f5633a70103c02)
- Parse user-facing release notes without technical metadata · [`6387d0e`](https://github.com/iaaryans/WEST/commit/6387d0e835cd5c162a8e1c67e2b95a202f719829)
- Redesign update prompt with clean feature-only changelog · [`646a333`](https://github.com/iaaryans/WEST/commit/646a3331b0893afe11718f2d57559083c4652319)
- Add regression tests for feature-only update notes · [`6b94210`](https://github.com/iaaryans/WEST/commit/6b94210df75d8007ebe92bffc54a4bd09dd2f5a7)
- Add user-facing WEST v0.5.13 release highlights · [`c0beaf5`](https://github.com/iaaryans/WEST/commit/c0beaf5d4dec08c5603b2775e31a474e3d8e7688)
- Publish authored changelog while preserving signed APK verification assets · [`b96a72a`](https://github.com/iaaryans/WEST/commit/b96a72aa0a3b4485c5a93b26e0705ee5b605ab8a)
- Refine now playing metadata, circular controls and compact seekbar · [`f0fd128`](https://github.com/iaaryans/WEST/commit/f0fd128483a053c6c158f6c92d7cd1c46ef5f0ed)
- Connect Home Continue Listening to existing full-screen player · [`9a71190`](https://github.com/iaaryans/WEST/commit/9a711901e8790b55cfc2c581887c4bbe5355f1cd), [`f6c5629`](https://github.com/iaaryans/WEST/commit/f6c562961803bc00aa66e09129849b59c9e1fcc7), [`8e55406`](https://github.com/iaaryans/WEST/commit/8e55406050fabd154ab71e3cddd98949beda9c2a)

</details>

<details>
<summary>PR #17 · 9 authored commits</summary>

[Pull request #17](https://github.com/iaaryans/WEST/pull/17)

- Modernize Settings dashboard and shared settings surfaces, headers and switches · [`e346abe`](https://github.com/iaaryans/WEST/commit/e346abee923ecfb9eb1dba87db53e4011acac27a)
- Apply compact Settings design to PlayerSettings · [`6084508`](https://github.com/iaaryans/WEST/commit/608450869e49910b63b46abd41834cb08ab315b5)
- Apply compact Settings design to DatabaseSettings · [`46d93e1`](https://github.com/iaaryans/WEST/commit/46d93e14c88a5102f5b949ce3bb4fb1e657a0bfe)
- Apply compact Settings design to OtherSettings · [`2a026c9`](https://github.com/iaaryans/WEST/commit/2a026c97ea2f5e9689f5ed3962596743bc7afa80)
- Apply compact Settings design to About · [`83f3464`](https://github.com/iaaryans/WEST/commit/83f34648c6f2b7fdddf286fd3cea1afe9b51202b)
- Add visual theme previews and grouped appearance controls · [`5b3eda3`](https://github.com/iaaryans/WEST/commit/5b3eda3c731317ddbc4bf85a7fa360cb11acf2db)
- Show actual cache usage and grouped storage controls · [`838d98d`](https://github.com/iaaryans/WEST/commit/838d98d6662a88f223cbeaba140acc52e9190e1f)
- Bump WEST to v0.5.14 (version code 29) · [`e0ab363`](https://github.com/iaaryans/WEST/commit/e0ab3632a37b028d10608185a41fe297efb1f148)
- Add WEST v0.5.14 settings redesign release notes · [`2eb5aa5`](https://github.com/iaaryans/WEST/commit/2eb5aa591968ebb344594ee91c05ebf41b04c75d)

</details>

<details>
<summary>PR #18 · 2 authored commits</summary>

[Pull request #18](https://github.com/iaaryans/WEST/pull/18)

- Remove black frame from WEST adaptive launcher icon · [`04d5fcb`](https://github.com/iaaryans/WEST/commit/04d5fcbbe281930da26547e36532cfef066465c2)
- Bump WEST to v0.5.15 for launcher icon fix · [`aa9cfcb`](https://github.com/iaaryans/WEST/commit/aa9cfcb66ebf0ccca39d383f2ad33ab84b5b9c36)

</details>

<details>
<summary>PR #19 · 3 authored commits</summary>

[Pull request #19](https://github.com/iaaryans/WEST/pull/19)

- Redesign WEST Library with direct actions and bump to v0.5.16 · [`c2975a0`](https://github.com/iaaryans/WEST/commit/c2975a0ef6ab20e2e10ed7700b86397d6c41ed90)
- Fix playlist sharing with short links and Netlify integration · [`ea699ee`](https://github.com/iaaryans/WEST/commit/ea699ee77315d3b2ab71f893255984bc7a797a11)
- Fix Library search Compose lint errors without disabling checks · [`1d60911`](https://github.com/iaaryans/WEST/commit/1d609112718d5cb4d9d42ebe9bc93def1f3e4fdd)

</details>

<details>
<summary>PR #20 · 4 authored commits</summary>

[Pull request #20](https://github.com/iaaryans/WEST/pull/20)

- Add WEST Together room playback and party backend · [`b9c701b`](https://github.com/iaaryans/WEST/commit/b9c701b7ac230e51c0b93ba7586923f39d6d0dc1)
- Add draggable animated Library category tabs · [`3df4ddc`](https://github.com/iaaryans/WEST/commit/3df4ddc79bc1e57250c2427d9a5571c61365b45c)
- Make origin test independent of deployment environment · [`de79111`](https://github.com/iaaryans/WEST/commit/de791116206774752eda929f06266f45408d6681)
- Configure live WEST Together server and cold-start timeout · [`c410ed2`](https://github.com/iaaryans/WEST/commit/c410ed2451f5c1fe17ee79684ec059a45214981e)

</details>

<details>
<summary>PR #21 · 2 authored commits</summary>

[Pull request #21](https://github.com/iaaryans/WEST/pull/21)

- Fix Together join input and hide server configuration · [`26811c9`](https://github.com/iaaryans/WEST/commit/26811c993045a75d17b655986bf4912bd047f5f7)
- Bump WEST to v0.5.18 for the Together join fix · [`bc56011`](https://github.com/iaaryans/WEST/commit/bc5601160d2b12ddae8de18197900291f20ddec6)

</details>

<details>
<summary>PR #22 · 4 authored commits</summary>

[Pull request #22](https://github.com/iaaryans/WEST/pull/22)

- Redesign Listen Together with WEST dynamic theme and full-screen party UI · [`894a81e`](https://github.com/iaaryans/WEST/commit/894a81ecc201236e1fdd98d3d3e5c4a193dd4c1d)
- Bump WEST version to 0.5.19 · [`ce33a9e`](https://github.com/iaaryans/WEST/commit/ce33a9ee74b6bf3b3563d7ce111192828c5639a6)
- Harden Together join, clock sync, reconnect and playback reconciliation · [`d9e8ade`](https://github.com/iaaryans/WEST/commit/d9e8ade367734646431a9396dda1820d7a46dbec)
- Fix v0.5.19 experimental Compose DialogProperties opt-in · [`664b3fe`](https://github.com/iaaryans/WEST/commit/664b3fe3c444cb4a35453d621269ac5558fcc346)

</details>

<details>
<summary>PR #23 · 8 authored commits</summary>

[Pull request #23](https://github.com/iaaryans/WEST/pull/23)

- Rework Together sync with BitChord-style intent debounce, sequence acknowledgements, drift cooldown and personal queue restoration · [`3631cb8`](https://github.com/iaaryans/WEST/commit/3631cb86647932ce5ce0f074d87705b1b3e0d3a1)
- Bump WEST to v0.5.20 · [`fa58d63`](https://github.com/iaaryans/WEST/commit/fa58d63d67375c31fcb4c043abb985e10f4c9ebb)
- Add BitChord-style party previews, live members, capacity, queue and activity state · [`5626b37`](https://github.com/iaaryans/WEST/commit/5626b37bc9b14fb1a089ca999f0091f8a2a8df95)
- Add party join confirmation, copy and paste invites, member capacity and shared queue controls to WEST UI · [`8ce0e85`](https://github.com/iaaryans/WEST/commit/8ce0e854a9eda929aa557e7764dc31d2bd585bbf)
- Add adaptive sync, buffer recovery, resumable party identity and host-only autoplay · [`827b465`](https://github.com/iaaryans/WEST/commit/827b4655cc7174052d24caae60a4abe6a0d00e58)
- Connect party autoplay to WEST radio recommendations and recover sessions after queue restoration · [`e117435`](https://github.com/iaaryans/WEST/commit/e117435939e76a14183ac453c379d3f8cf49410b)
- Show live Together connection and listener count in collapsed mini player · [`06e7950`](https://github.com/iaaryans/WEST/commit/06e7950516df4b6ff89dc4165bd6cb6d7456f0da)
- Add party autoplay switch and human-readable sync status · [`3a9e45f`](https://github.com/iaaryans/WEST/commit/3a9e45fc9eeb3f13cbdd881c0f00b4a841bc1d57)

</details>

<details>
<summary>PR #24 · 4 authored commits</summary>

[Pull request #24](https://github.com/iaaryans/WEST/pull/24)

- Optimize party transitions, clock resampling, queue caching and automatic prepare · [`c3a969b`](https://github.com/iaaryans/WEST/commit/c3a969bbc95bde779ee6282bf210d789de707cec)
- Keep active Together playback service alive across screen-off song transitions · [`4a3d6eb`](https://github.com/iaaryans/WEST/commit/4a3d6ebfc0358828119bedb566f88ab25970c6ac)
- Stabilize party foreground lifetime, wake-lock renewal and player initialization · [`976c232`](https://github.com/iaaryans/WEST/commit/976c2327490d5721de6cb9afe534474615e16673)
- Preserve active media source, bound recovery retries and detect stale party sockets · [`5c63308`](https://github.com/iaaryans/WEST/commit/5c633082f127c1d61506d53bc88db2047b162982)

</details>

<details>
<summary>PR #25 · 4 authored commits</summary>

[Pull request #25](https://github.com/iaaryans/WEST/pull/25)

- Extend party playback state with revision-scoped prepare barrier · [`b94f682`](https://github.com/iaaryans/WEST/commit/b94f682de57e67cd0e1e21782675ffcefd74dc94)
- WEST v0.5.22: coordinated party starts, drift policy and bounded next-track warm-up · [`2f138d5`](https://github.com/iaaryans/WEST/commit/2f138d58145dabcf93485b3b1380439a5c8b237d)
- Verify Together backend regression tests alongside Android CI · [`7c045c8`](https://github.com/iaaryans/WEST/commit/7c045c80dafa58b49fdb178165f9d19192c9758a)
- Harden Together clock sampling, versioned commands and adaptive playback scheduling · [`d8ec3eb`](https://github.com/iaaryans/WEST/commit/d8ec3ebf7e5ffb42033d09207a07243ea4c256c6)

</details>

<details>
<summary>PR #26 · 3 authored commits</summary>

[Pull request #26](https://github.com/iaaryans/WEST/pull/26)

- Redesign WEST internal music pages and bump to v0.5.23 · [`e4f1eae`](https://github.com/iaaryans/WEST/commit/e4f1eaebd3b5d78b708d903fbebf72c5c0c289e5)
- Refine WEST Together room design and player status pill · [`4f7dbb1`](https://github.com/iaaryans/WEST/commit/4f7dbb1e4a6134ed327285399dd31a6c99971dc7)
- Restore missing web catalog API implementations and backend regression coverage · [`e6cd226`](https://github.com/iaaryans/WEST/commit/e6cd22681282713c30e78a94d9cbc9c1b2d38a15)

</details>

<details>
<summary>PR #27 · 4 authored commits</summary>

[Pull request #27](https://github.com/iaaryans/WEST/pull/27)

- Polish WEST dock and detail surfaces; redesign Timed Mix and Spotify Import for v0.5.24 · [`aa4d8c2`](https://github.com/iaaryans/WEST/commit/aa4d8c256db1a4bbd919ec52216e88dd5d8eba51)
- Prioritize current listening context and add WEST Smart Queue modes · [`3154468`](https://github.com/iaaryans/WEST/commit/31544686da435646d829201ee6be5b8bf00a1c77)
- Redesign Now Playing and Listening Insights with draggable bottom tabs · [`a438a45`](https://github.com/iaaryans/WEST/commit/a438a451be7db40225c466d6bfb5987c9d1d0423)
- Fix Timed Mix unresolved Android resource import · [`4062466`](https://github.com/iaaryans/WEST/commit/4062466e8d3afe2061d8b95db705492e9ea3b668)

</details>

<details>
<summary>PR #28 · 2 authored commits</summary>

[Pull request #28](https://github.com/iaaryans/WEST/pull/28)

- Introduce floating capsule navigation for WEST v0.5.25 · [`d20124a`](https://github.com/iaaryans/WEST/commit/d20124a4ace585d57b91ae89b74b49dddb62cdf2)
- Remove Smart Queue header and keep recommendation options in queue menu · [`f624a67`](https://github.com/iaaryans/WEST/commit/f624a673d7327fd90971da9b7205f801a782455f)

</details>

<details>
<summary>PR #29 · 1 authored commits</summary>

[Pull request #29](https://github.com/iaaryans/WEST/pull/29)

- WEST v0.5.26: Render AI search, smarter queue, storage and release signing · [`665e920`](https://github.com/iaaryans/WEST/commit/665e9202c6130b52abc1cd34cccbbab55e8c3274)

</details>

<details>
<summary>PR #30 · 1 authored commits</summary>

[Pull request #30](https://github.com/iaaryans/WEST/pull/30)

- WEST v0.5.27: optional Cloudflare gateway and direct Render fallback · [`702d55a`](https://github.com/iaaryans/WEST/commit/702d55a7dc4de29bb08b1300b6f5342075d7447f)

</details>

<details>
<summary>PR #31 · 1 authored commits</summary>

[Pull request #31](https://github.com/iaaryans/WEST/pull/31)

- WEST v0.5.28: privacy, verified updates, cache and connection reliability · [`0931c27`](https://github.com/iaaryans/WEST/commit/0931c273499d3ccccd36ee2a13f1f1bff1bf3f62)

</details>

<details>
<summary>PR #32 · 12 authored commits</summary>

[Pull request #32](https://github.com/iaaryans/WEST/pull/32)

- Prepare Together 2.0 Durable Objects migration contract and timeline parity tests · [`3d191ab`](https://github.com/iaaryans/WEST/commit/3d191ab350c8128fddce344bd99fdce15725b077)
- Implement isolated Together 2.0 Durable Object staging engine · [`0edc9ee`](https://github.com/iaaryans/WEST/commit/0edc9eede80d659d9e519d4fb90c1ca32293984d)
- Document staging Worker build settings and trigger staging deployment · [`3dcac2e`](https://github.com/iaaryans/WEST/commit/3dcac2e6f60d5112a37a7d17d32e8e57e8528476)
- Add opt-in Together 2.0 private Android test candidate · [`b5eafd6`](https://github.com/iaaryans/WEST/commit/b5eafd6f06a0b416191c8181b47d0fcb3750e0f2)
- Fix Compose experimental API opt-in in Together staging dialog · [`82ee724`](https://github.com/iaaryans/WEST/commit/82ee72456d5f973aae89e9e6e5c36065c11f9286)
- Prepare isolated Together production admission and host recovery candidate · [`7c5db76`](https://github.com/iaaryans/WEST/commit/7c5db76ed89e43b2579acc62c88c27d166381a07)
- Integrate versioned Together v2 authority with existing Android playback UI · [`eecd28e`](https://github.com/iaaryans/WEST/commit/eecd28ef751af11a4eee3b2162cdac1aa9028fc6)
- Trigger isolated Together Worker deployment after branch setup · [`469763e`](https://github.com/iaaryans/WEST/commit/469763efa8bfe417c86fce9c79c1ac442d7fe2af)
- Add expiring isolated runtime test gate with public access disabled · [`af13ad1`](https://github.com/iaaryans/WEST/commit/af13ad195f9e7f24130a32eb5da96d2f8722f37f)
- Recover authenticated room membership and exercise the candidate on Android emulator · [`fd4d5cd`](https://github.com/iaaryans/WEST/commit/fd4d5cd84860f5bf581f0fb5cfead56d87f6a157)
- Exercise current Search controls in Android regression tests · [`581b72f`](https://github.com/iaaryans/WEST/commit/581b72faa2168b46f8902e8afe6a14549535d9c4)
- Select the history filter before exercising typo-tolerant search · [`486c991`](https://github.com/iaaryans/WEST/commit/486c99173c9158501a543dff9ad38a41268859b2)

</details>

<details>
<summary>PR #34 · 18 authored commits</summary>

[Pull request #34](https://github.com/iaaryans/WEST/pull/34)

- Align Home shelves and move listening history into Insights · [`74c3c1e`](https://github.com/iaaryans/WEST/commit/74c3c1eba22afcef02970f6e34d47f427b569567)
- Simplify Listening Insights into Overview, Top Charts and Activity · [`ced6515`](https://github.com/iaaryans/WEST/commit/ced6515cefc5564e1d1033385d4d3adb101e4b6d)
- Prepare WEST v0.5.30 (versionCode 46) · [`a6d8ef6`](https://github.com/iaaryans/WEST/commit/a6d8ef680984cf51e7897d73381f2dce79cb71fc)
- Replace Paste with animated contextual copied-text suggestion · [`8980758`](https://github.com/iaaryans/WEST/commit/8980758ae67ee7302461d03aee16dafcde129eab)
- Redesign Wrapped with colorful year preview and immersive stories · [`87577f0`](https://github.com/iaaryans/WEST/commit/87577f087034d6cb7d7ef1570f29e1e5f946a80e)
- Update WEST About team names and UX designer credit · [`e2e2f61`](https://github.com/iaaryans/WEST/commit/e2e2f61f19dcae45ed986c9302add8cd3d2a8690)
- Remove redundant shortcuts shelf from bottom of Home · [`b4aa771`](https://github.com/iaaryans/WEST/commit/b4aa7710d890db19520b7c7833d239938912cba5)
- Place floating mini-player above the bottom navigation dock · [`eda9925`](https://github.com/iaaryans/WEST/commit/eda99252d8e6e81fdb8191a273559d80e6eeca6b)
- Add WEST Signature appearance preset using existing dynamic dark theme · [`ed9c83e`](https://github.com/iaaryans/WEST/commit/ed9c83e48076ff4f3e389d819cfc4d746a10247e)
- Add WEST Immersive Audio settings and native audio capability indicators · [`88707d4`](https://github.com/iaaryans/WEST/commit/88707d4872be90cd608a3697917754c09099623e)
- Respect native Dolby Atmos device effects and link supported controls · [`2ffc7e5`](https://github.com/iaaryans/WEST/commit/2ffc7e5d8327ee34b92db220923b1c5c9789876d)
- Polish Audio Studio with lifecycle-scoped Sonic Aura and collapsed native controls · [`063f70b`](https://github.com/iaaryans/WEST/commit/063f70b4de6d43ba258d5438b1601b6ac79d7bd8)
- Add optional WEST stereo DSP, equalizer, profiles and safe original bypass · [`ceeed3d`](https://github.com/iaaryans/WEST/commit/ceeed3d97da937d090435da08931f577d4df4e53)
- Enable development branch Android build and regression checks · [`06ca0e0`](https://github.com/iaaryans/WEST/commit/06ca0e045fbc683751c642c581494646ae49669d)
- Fix Wrapped full-screen dialog experimental Compose API compilation · [`70055f2`](https://github.com/iaaryans/WEST/commit/70055f2a4d54a8510494381ecaadeda8abd3bf09)
- Fix Wrapped story remember lint with explicit typed slide builder · [`0ba9ceb`](https://github.com/iaaryans/WEST/commit/0ba9cebae62a71e962d9b2a89c19e0ba64b25979)
- Add player Audio Studio shortcut, PCM-reactive aura and safe attenuation normalization · [`5defd09`](https://github.com/iaaryans/WEST/commit/5defd09b6a5ca08f81a3d798255208b67faa47d6)
- Add local headphone profile previews and testable quality and prefetch planning without playback changes · [`4748bca`](https://github.com/iaaryans/WEST/commit/4748bca78cc639700503a3edc70d9df95500c18f)

</details>

<details>
<summary>Other reachable history</summary>

- WEST v0.5.26: hybrid gateway, AI search, ranking, cache and signing security · [`12584f2`](https://github.com/adarsh01-cyber/WEST/commit/12584f2ccc27e9b5c76f952a825b185457d374a2)
- Add Cloudflare deployment initialization note · [`0ba87f7`](https://github.com/adarsh01-cyber/WEST/commit/0ba87f75fe264daa6790c5202a6e4dc2ded7c5c0)
- docs: update release links and document fork contributions · [`54e5afd`](https://github.com/adarsh01-cyber/WEST/commit/54e5afd0ea831f24f80ab8327758cae841a13f65)

</details>
