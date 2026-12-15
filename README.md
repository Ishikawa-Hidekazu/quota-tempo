# QuotaTempo

> Plan your AI week, not just your usage.

[![CI](https://github.com/Ishikawa-Hidekazu/quota-tempo/actions/workflows/ci.yml/badge.svg)](https://github.com/Ishikawa-Hidekazu/quota-tempo/actions/workflows/ci.yml)
[![Latest release](https://img.shields.io/github/v/release/Ishikawa-Hidekazu/quota-tempo)](https://github.com/Ishikawa-Hidekazu/quota-tempo/releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![macOS 14+](https://img.shields.io/badge/macOS-14%2B-black.svg)](docs/user-guide.md)

**[Download QuotaTempo](https://github.com/Ishikawa-Hidekazu/quota-tempo/releases/latest)** · [Japanese guide](docs/user-guide.ja.md) · [Feedback and questions](https://github.com/Ishikawa-Hidekazu/quota-tempo/discussions/2) · [Development story](https://taupe.site/entry/quotatempo-weekly-ai-capacity-planner/)

QuotaTempo is a weekly AI capacity planner for Codex and Claude. Use either provider by itself or compare both. It is intended to show what you can use today before the weekly reset, without turning provider credentials or session history into application data.

V1 presents accurate numbers and a neutral side-by-side comparison. It does not recommend which provider to use; each user makes that decision from their own work context.

[![Watch the 12-second QuotaTempo menu-bar demo](https://ishikawa.co/assets/video/quotatempo-demo-v013-landscape-poster.jpg)](https://ishikawa.co/en/products/quotatempo/#quota-demo)

[Watch the 12-second demo](https://ishikawa.co/en/products/quotatempo/#quota-demo) of the menu-bar label, weekly comparison, and display modes. It uses a v0.1.3 fixture, not live quota readings; your values will differ.

[Try the interactive reading example](https://ishikawa.co/en/products/quotatempo/#quota-reading).
Open **Try reading the display** to compare four fictional states without
connecting a provider account. Then use **Download QuotaTempo** on that page and
follow the [installation guide](docs/user-guide.md).

## Status

QuotaTempo remains under active development. Public builds are signed with a Developer ID, notarized by Apple, and distributed through [GitHub Releases](https://github.com/Ishikawa-Hidekazu/quota-tempo/releases/latest). The current release has no time limit. The delivery model and pricing of future releases or additional features have not been decided.

QuotaTempo contains deterministic planning math, a native macOS menu-bar app with a focused first-run and reopenable application window, a bounded Codex app-server reader with verified official-desktop discovery and capability fallback, a hardened local snapshot store, an automatic local-first Claude adapter, provider selection, opt-in login launch, actionable compatibility diagnostics, and direct access to the bundled product policies.

When recognized local Claude observations lack current reset times, QuotaTempo can launch the already-installed, signed-in Claude Code CLI in a bounded pseudo-terminal and read its rendered `/usage` panel. It does not request provider credentials or depend on CodexBar.

Version 0.1.10 introduced an optional **Claude Desktop** connection for people
signed in only to Claude Desktop. It reads current usage and provider-reported
reset times without a Claude Code login or an open Chrome tab. **Automatic**
remains the default. Desktop access requires explicit consent and a separate
macOS permission action; its values never mix with CLI or browser accounts.
Provider changes may prevent QuotaTempo from retrieving usage data. See the
[connection guide](docs/user-guide.md#claude-desktop-connection) and
[privacy boundary](PRIVACY.md#opt-in-claude-desktop-connection).

An optional **Claude Code usage** section also compares weekly and five-hour
values from an explicitly connected Code session. It is separate from the main
provider rows: its account and provider freshness are unverified, and its values
never change W/P or planning. The [setup guide](docs/claude-code-usage.md) explains
the bundled, project-local plugin tools, prerequisites, connection and removal.
No extra setup is required to continue using the ordinary Codex or Claude rows.

## First launch: find your weekly status

1. Confirm that the QuotaTempo guide opens in its own window.
2. Choose Codex, Claude, or both. Start with a supported provider already signed in on your Mac; no manual credential entry into QuotaTempo is needed.
3. Choose **Full**, **Compact**, or **Icon only** for the menu-bar label.
4. Open the menu-bar item and confirm that each enabled provider shows a weekly status or a support-safe availability message.

The default is **Icon only**: open that menu-bar item to see the values, or choose
**Full** / **Compact** to show the provider names and values in the menu bar.
For a first reading, look for **Weekly left**, **Target now**, and **Source state**.
`P` is an even-pace reference, not guaranteed usable capacity. A dash or waiting
message is not 0% remaining. For the optional Claude Desktop connection, follow
the [consent and macOS access steps](docs/user-guide.md#claude-desktop-connection)
and the displayed next allowed update time; Refresh does not bypass provider waits.
The separate Claude Code comparison plugin is not required for these provider rows.

This fixture screenshot shows the expected layout. Your values and provider availability will differ.

![Expected QuotaTempo weekly comparison layout with Codex and Claude rows](docs/assets/fixture-menu-en.png)

Prefer not to use GitHub? Choose **Send feedback** beside **How to read**, or in
the first-run guide, to open an editable email draft. This is available even
before setup is complete or while usage is waiting or unavailable. Review and
edit the draft, then send or cancel in your mail app; QuotaTempo does not send
email for you. If your mail app cannot open, use the
[product-page contact option](https://ishikawa.co/en/products/quotatempo/).

For general questions and first impressions, join the [QuotaTempo discussion](https://github.com/Ishikawa-Hidekazu/quota-tempo/discussions/2). If the first run is unclear or stops before this point, use the privacy-safe [QuotaTempo feedback form](https://github.com/Ishikawa-Hidekazu/quota-tempo/issues/new?template=public_beta_feedback.yml). Do not include quota percentages, reset dates or times, credentials, prompts, transcripts, provider files, or private paths.

## Download and install

QuotaTempo currently supports Apple silicon Macs running macOS 14 or later. Choose one installation method:

### ZIP (Finder)

1. Download the notarized ZIP and its SHA-256 from the [latest GitHub release](https://github.com/Ishikawa-Hidekazu/quota-tempo/releases/latest).
2. Verify the downloaded ZIP against the SHA-256 published in the release.
3. In Finder, double-click the ZIP, then drag `QuotaTempo.app` into Applications. Using Finder ensures macOS records the user-approved move and avoids launching the app from App Translocation.
4. Open QuotaTempo from Applications. The first-run window explains the menu-bar modes.

### Homebrew (third-party Cask)

This installs the same notarized release. The command explicitly trusts only this Cask, adds the QuotaTempo repository as its source, and installs the app:

```bash
brew trust --cask ishikawa-hidekazu/quotatempo/quotatempo && brew tap ishikawa-hidekazu/quotatempo https://github.com/Ishikawa-Hidekazu/quota-tempo.git && brew install --cask ishikawa-hidekazu/quotatempo/quotatempo
```

Open QuotaTempo from Applications after installation. The first-run window explains the menu-bar modes.

Upgrade later with:

```bash
brew upgrade --cask ishikawa-hidekazu/quotatempo/quotatempo
```

Do not bypass Gatekeeper if macOS rejects the app. See the full [installation and usage guide](docs/user-guide.md) or the [Japanese guide](docs/user-guide.ja.md).

Install the latest public release from GitHub or Homebrew. Releases from 0.1.0 onward support later updates through **Check for Updates...** or `brew upgrade`. The updater uses a signed HTTPS feed, sends no system profile or quota data, and never forces silent installation.

## Product focus

The primary view is weekly:

```text
         WEEKLY LEFT   TARGET NOW   VS TARGET
Codex            34%          48%      -14 pts
Claude           60%          48%      +12 pts
```

The detail view may add:

- Weekly reset
- Next checkpoint
- Checkpoint target
- Available until then
- Status

`TARGET NOW` is the ideal remaining capacity at the current instant. **Weekly reset** is the end of the provider's current weekly quota window. **Next checkpoint** is the next 24-hour planning boundary counted backward from that reset, not a local calendar-day boundary. Detailed timestamps include the localized weekday. A safely projected Claude reset is labeled **Weekly reset (estimated)** and also marks the plan as `P≈`. Differences are percentage points (`pts`), not percentage changes.

OpenAI may occasionally provide a one-time [banked Codex reset](https://help.openai.com/en/articles/20001498-how-banked-codex-resets-work). Applying a full reset refreshes the provider's five-hour and weekly windows and changes the weekly reset date. QuotaTempo does not discover, activate, or manage reset offers. After applying one in Codex, confirm the new window in Codex Settings › Usage, then choose **Refresh** in QuotaTempo. The next successful provider observation replaces the earlier window and recalculates `W`, `P`, and the checkpoint schedule. An automatic or global reset may happen without creating a banked reset; QuotaTempo follows the reported window but does not claim why it changed.

Five-hour quota is secondary. It belongs in detail or in an immediate-risk warning, not in the primary weekly table.

The menu-bar label is weekly-first and can be changed inside the popover:

```text
Full       Codex W34/P48 ↓14 · Claude W60/P48 ↑12
Compact    Codex 34↓14 · Claude 60↑12
Icon only  [neutral metronome glyph]
```

`W` means weekly capacity left, `P` means an even seven-day reset-relative plan at the current instant, and the arrow shows how far the balance is above or below that plan. `W?` marks the last observed balance while a current refresh is pending; QuotaTempo withholds its difference from `P`. Icon only is the first-run default so a crowded or notched menu bar is less likely to hide the item. The focused first-run guide previews and selects all three modes, and the choice remains available in the operational view. It is stored by QuotaTempo itself and does not change provider settings. QuotaTempo does not assume a weekday-only work schedule in V1.

Full and Compact use the plain-text names Codex and Claude in both the menu bar and accessibility output. Icon only retains the neutral metronome symbol. No provider logos are bundled. Trademark boundaries are recorded in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## V1 boundary

The local/CLI rules below describe **Automatic** acquisition. The optional
Desktop connection instead follows its separate consent, in-memory observation
and persistent scheduling contract in [Privacy](PRIVACY.md).

- Providers: Codex, Claude, or both. At least one remains enabled.
- Codex candidate source: a bounded read through the official Codex app-server.
- Claude candidate sources: Claude Desktop plan history and Claude Code's local usage cache. Desktop history can inherit a still-current exact reset only when its organization matches the Claude Code account, Desktop's current account identifier matches that same account, and both observations belong to the same quota window. Otherwise the sources remain separate. An experimental CLI decoder remains test-only because the current official CLI did not return quota windows to a bounded `get_usage` control request.
- The interactive `/usage` fallback uses a complete, current local observation when available; otherwise it strictly parses the current CLI panel. The app schedules automatic refresh every 15 minutes and uses a 14-minute last-attempt guard so timer jitter cannot skip a cycle; explicit Refresh probes immediately. A verified recent Desktop balance with a compatible exact reset remains usable when the Claude Code CLI is signed out. An unverified Desktop observation cannot inherit an exact reset. A verified observation from a different account replaces the previous account immediately, even when its timestamp is older. Claude Code's nonessential-traffic suppression is intentionally not enabled because it also blocks the usage request. The old noninteractive `get_usage` decoder remains test-only.
- Claude model-specific weekly buckets and Extra Usage are excluded until a stable official contract exists.
- CodexBar is a reference and competitor, not a runtime dependency.
- Provider adapters normalize only recognized quota metadata. Raw provider responses are not stored.

## Build and test

For the signed and notarized QuotaTempo release, start with the [installation and usage guide](docs/user-guide.md). A [Japanese guide](docs/user-guide.ja.md) is also available. Ad-hoc development packages are local verification artifacts and must not be redistributed as public builds.

Requirements: macOS 14 or later and Swift 6.

```bash
swift build
bash scripts/test-swift.sh
./scripts/test-release-policy.sh
./scripts/test-distribution-policy.sh
./scripts/render-fixture-proof.sh
./scripts/test-menu-bar-refresh.sh
```

On macOS Command Line Tools, use
`DEVELOPER_DIR=/Library/Developer/CommandLineTools bash scripts/test-swift.sh`.
The wrapper supplies both Swift Testing runtime search paths; use it for filtered
tests and temporary checkouts too. It does not change the global Xcode selection.

The separate Desktop acceptance preview can be built locally with
`bash scripts/build-desktop-integration-preview.sh`. It starts disconnected until
explicit consent. That versioned consent preference enables reconnection after
app restarts; Disconnect, turning Claude off, or scheduling repair revokes it.
It does not replace or launch the installed app.
If macOS access is missing, the preview provides an explicit **Allow macOS access**
action. Startup, timers and ordinary refreshes never open a Keychain dialog.
Choose **Always Allow**, not the one-time **Allow**, to complete background access.
This grants the app ongoing access to Claude Desktop's protected storage key.
Disconnect stops acquisition and automatic reconnection; it does not revoke the
macOS grant. Permission after restart or a later macOS change is not guaranteed.
For removal, follow [Desktop preview removal](PRIVACY.md#desktop-preview-removal),
including the separate, manual removal of this app's ongoing Keychain permission.
If scheduling storage cannot be opened, the preview disconnects and revokes its
remembered consent. Resolve the storage problem, then use **Connect Desktop** again.
For local signed acceptance builds, the preview builder accepts the paired
`--sign-identity "Developer ID Application: Name (TEAMID)" --team-id TEAMID`
options. This signs the preview only; it does not notarize or approve a release.
Normal builds include the opt-in Desktop connection but exclude the preview's
headless acceptance entry point. Distribution packaging rejects preview builds.
The browser host, bridge and fixture products exclude Desktop authentication code. See
[acquisition research and release gates](docs/claude-acquisition-research.md)
before interpreting synthetic QA as release readiness.

For explicitly authorized live QA, the signed preview executable accepts only
the following exact argument sequence:

```sh
/absolute/path/preview.app/Contents/MacOS/QuotaTempo \
  --desktop-acceptance --consent-desktop-read-only \
  --acknowledge-provider-permission-unconfirmed
```

This bounded headless check uses the application's Desktop connection controller
and its existing scheduling store. It does not initialize the UI, start Codex or
the Claude CLI, open a browser, request macOS permission, or save connection
consent. Close an existing Desktop preview first and start after its displayed
**Next allowed update**; never delete its scheduling record to avoid a wait.
Do not start the UI again during the check: a lock conflict revokes its saved
consent and requires **Connect Desktop** again. An initial scheduling wait can
exhaust the fixed check deadline and is not a successful acceptance result.
Two new exact observations at least five minutes apart
are required, within eleven minutes. The independent process watchdog stops
unresponsive work after eleven and a half minutes. Permission, authentication,
provider-wait and storage errors stop the check. Its output contains only fixed
statuses and normalized quota/timing metadata; keep personal quota reports out
of public issues. A successful check does not certify native UI interactions,
restart consent, sleep/wake, natural credential renewal or weekly rollover.

`test-menu-bar-refresh.sh` launches a provider-disabled, isolated QA bundle and verifies through macOS accessibility metadata that a closed menu-bar label adopts a newly available reset time through its one-minute clock. It does not click the menu or read the installed app's storage.

Build a local menu-bar-only macOS app bundle with a deterministic file inventory:

```bash
./scripts/build-app-bundle.sh
open dist/QuotaTempo.app
```

The bundle sets `LSUIElement`, places the app at `Contents/MacOS/QuotaTempo`, its original application icon at `Contents/Resources/QuotaTempo.icns`, localization resources at `Contents/Resources/QuotaTempoCoreResources`, and the license/privacy/support/update documents under `Contents/Resources`. Development-only fixtures and the rollback-only Claude bridge are not included. It records per-file SHA-256 values at `Contents/Resources/SHA256SUMS`. It never installs a login item automatically. A user may opt in through **Launch at login** only after moving the app to `/Applications` or the user's `Applications` folder. Provider-disabled QA copies never query the macOS login-item service. Distributed binaries are checked for developer home paths.

The current support matrix is macOS 14 or later on Apple silicon, with the official Codex app or CLI and Claude Desktop or Claude Code already signed in. QuotaTempo does not perform either provider's login. Unsupported or changed provider data fails closed. When Claude supplies a current balance after its last confirmed reset expires, QuotaTempo may project that exact weekly cadence once only when the new balance has increased, and marks the plan with `≈`. It never chains estimates. A valid weekly balance without confirmed or one-window projected timing remains visible, while its plan is labeled **Reset time unavailable**. Claude Desktop history does not supply reset metadata: a same-account Claude Code cache or signed-in `/usage` panel must provide a current exact reset. This local-only approach cannot guarantee a new exact reset after every weekly rollover when Claude Code remains signed out. A balance still attached to an elapsed reset is hidden as **Waiting for new quota window** until a current observation arrives.

That reset limitation applies to Automatic's local-history fallback. The opt-in
Desktop connection obtains provider-reported resets directly and never extends
an expired reset by seven days. It displays a failure or waiting state when a
new observation cannot be validated.
Provider changes may prevent QuotaTempo from retrieving usage data.

To create a Developer ID-signed stable package from a clean tree, run:

```bash
./scripts/package-release.sh dist/signed "$DEVELOPER_ID_APPLICATION_IDENTITY"
./scripts/verify-release.sh dist/signed --skip-launch
```

This produces a stable Developer ID-signed ZIP, external SHA-256 file, and metadata record ready for the separate notarization step. The identity value must name an owner-installed `Developer ID Application` certificate; the script does not accept credentials. Package-time verification checks the embedded source commit, build, channel, signature class, icon, architecture, and developer-path boundary without launching the extracted production-identifier copy. The dedicated isolated QA scripts use provider-disabled or QA-identifier bundles and cannot query the user's login-item record. CI tests ad-hoc RC reproducibility in an isolated clean fixture checkout; repeated packaging there is byte-identical, while independent fresh clones are outside that guarantee because linker-generated Mach-O UUIDs may differ.

Before the first notarization on a Mac, create the reusable `quotatempo-release` profile in that Mac's Keychain. Run the following command locally, and enter an Apple app-specific password only at the secure prompt. Never put the password in a command, file, issue, or chat:

```bash
xcrun notarytool store-credentials quotatempo-release --apple-id YOUR_APPLE_ACCOUNT_EMAIL --team-id 9AQKR642UU
./scripts/check-notary-profile.sh
```

The profile name is public configuration; the password stays in Keychain. Keep this profile across releases. On each release, run the read-only check first. If it fails, check the network and Keychain before creating another app-specific password. Apple Account password changes can revoke app-specific passwords, so this setup cannot be guaranteed forever.

After creating a Developer ID-signed release directory, submit it through the stored profile and write the stapled artifact to a new directory:

```bash
./scripts/notarize-release.sh dist/signed dist/notarized
```

The script validates the signed input, performs one `notarytool --wait` submission, staples the accepted ticket, verifies it with `stapler` and `spctl`, then regenerates the ZIP, SHA-256, and release metadata without overwriting the signed input. It does not accept Apple credentials as command-line arguments.

`verify-release.sh` accepts a Developer ID-signed stable intermediate before notarization. Use `--require-notarized` only for the final public artifact; `notarize-release.sh` applies that stricter check automatically after stapling.

For a notarized stable release, generate the signed Sparkle appcast and the Homebrew Cask from the verified release metadata:

```bash
./scripts/generate-appcast.sh dist/notarized dist/appcast
./scripts/render-homebrew-cask.sh dist/notarized Casks/quotatempo.rb
```

Both generators require stable, Developer ID-signed, notarized release metadata and re-run full release verification. The appcast generator uses the explicitly selected Sparkle EdDSA account in the login Keychain, verifies that its public key matches the one embedded in QuotaTempo, and refuses unsigned output. The Cask renderer derives the archive SHA-256 rather than accepting it as manual input. Publishing either artifact remains a separate release operation.

Run the development app locally (this can access enabled providers; it is not fixture-only):

```bash
swift run QuotaTempo
```

The following acquisition description applies to Codex and Claude's default
**Automatic** source. The opt-in **Claude Desktop** connection instead uses the
separate authentication, five-minute polling and in-memory observation boundary
documented in [Privacy](PRIVACY.md#opt-in-claude-desktop-connection).

The app reads its own schema-versioned normalized Application Support records and recognized Claude usage and account-identity fields. Snapshot reads are size-bounded and reject symlinks, non-regular files, invalid provider/source combinations, and invalid state or window semantics; one explicit pre-RC13 unversioned format remains readable for upgrade continuity. It combines the newest local utilization with a reset timestamp only when one-way SHA-256 account-owner and organization fingerprints confirm that both observations belong to the same Claude account and quota window. Raw account and organization UUIDs are never persisted. On launch, every 15 minutes while running, after the Mac wakes, and when the user chooses **Refresh**, it refreshes only enabled providers. Claude observations are refreshed automatically every 15 minutes while running; explicit Refresh runs immediately. It may ask the installed official Codex app-server for rate-limit metadata through a bounded child process and rereads the recognized local Claude observations. Menu-open and automatic refreshes retain provider-specific last-attempt guards (five minutes for Codex, 14 minutes for Claude to tolerate timer jitter) and a one-in-flight limit per provider. Cached presentation appears before normalized storage and provider preparation continue away from the main actor. Codex checks at most three recognized candidates. A desktop-bundled executable is accepted only when the outer app and nested executable satisfy the pinned OpenAI identifier and Team ID requirements with strict nested-code validation. Capability failures may fall through to the next candidate; an explicit provider restriction stops immediately. A normalized version probe runs only after all candidates fail, and known `0.133.x` or earlier installations receive an update-specific message. It does not decode or retain provider credentials, tokens, cookies, Keychain values, prompts, transcripts, sessions, raw account identifiers, local paths, or raw responses.

The first launch focuses an independent application window so opening QuotaTempo has an immediate visible result even when its menu-bar item is hidden behind a notch. The guide explains provider selection, `W`, `P`, `P≈`, and the comparison arrows, previews Full, Compact, and Icon only, and lets the user choose among them without requiring provider credentials. Opening QuotaTempo again from Applications brings the window forward; opt-in login launch remains silent after onboarding. Reopen the guide with **How to read**. In Compact mode, an estimated plan is shown as `75↑25 P≈`, so the marker cannot be mistaken for an estimate of the measured weekly balance. **Copy diagnostics** places only the app version, operating-system version, enabled providers, source kinds, freshness, and acquisition states on the clipboard; quota percentages, reset times, paths, credentials, and session content are excluded. The **Legal** menu opens the bundled license, privacy policy, update policy, third-party notices, and support route.

Use **Quit QuotaTempo** at the bottom of the popover to stop the app. If you
installed the optional Code plugin, first disconnect it and follow the
[Code removal steps](docs/claude-code-usage.md#before-removing-quotatempo) while the
app, staged package and management receipt are still available. Removing the app
alone leaves the Code plugin installed.

Then turn off **Launch at login** if enabled, quit the app, and remove
`QuotaTempo.app`. To erase the last saved observations, remove only `codex.json`
and `claude.json` from the directory documented in [PRIVACY.md](PRIVACY.md).
Do not delete the whole Application Support directory while any project uses
its Code packages or a management operation is uncertain. The same policy
documents the `co.ishikawa.QuotaTempo` preference domain for erasing display,
provider-selection, and onboarding preferences.

If you enabled the **Claude Desktop** connection, also follow the
[permission-removal steps](PRIVACY.md#desktop-connection-removal). Removing the app
does not remove its macOS Keychain grant. If you separately tested a local preview,
also follow the [preview cleanup steps](PRIVACY.md#desktop-preview-removal).

## Fixture-only visual proof

| English first-run guide | Japanese first-run guide |
| --- | --- |
| ![QuotaTempo English first-run guide explaining the weekly comparison](docs/assets/fixture-onboarding-en.png) | ![QuotaTempo Japanese first-run guide explaining the weekly comparison](docs/assets/fixture-onboarding-ja.png) |

| English baseline | Codex-only selection |
| --- | --- |
| ![QuotaTempo English fixture showing Codex and Claude weekly comparison](docs/assets/fixture-menu-en.png) | ![QuotaTempo English fixture showing Codex as the only enabled provider](docs/assets/fixture-menu-codex-only.png) |

| Japanese baseline | Japanese degraded-state proof |
| --- | --- |
| ![QuotaTempo Japanese fixture showing Codex and Claude weekly comparison](docs/assets/fixture-menu-ja.png) | ![QuotaTempo Japanese fixture showing stale and unavailable states](docs/assets/fixture-menu-ja-degraded.png) |

## Experimental browser bridge (unreleased)

This branch adds an **opt-in Chrome extension and native messaging host**, separate from the released Desktop/CLI path. It aims to obtain a current weekly balance and exact reset without Claude Code login when the user is signed in to Claude on the web. It is not a Desktop-only solution and does not require or use CodexBar.

The extension is disabled until connected by the user. Chrome makes same-origin web requests with its own existing session; QuotaTempo never reads or exports cookie/token values. The extension pins one account and organization, checks the account before and after the request, and forwards only normalized quota metadata. The app uses the browser observation as a whole, labels its source, and never joins its reset to Desktop or CLI values. A connected Claude tab is required; there is no tab creation or foregrounding.

See [setup and limitations](BrowserExtension/README.md), the [privacy policy](PRIVACY.md), and [fixed-source acquisition research](docs/claude-acquisition-research.md). Provider changes may prevent QuotaTempo from retrieving usage data. Automated fixture tests are not proof of live acquisition. Installed-extension acquisition, account changes, browser restarts, and a real weekly rollover must pass before this route is released as reliable. This work does not make the separate Desktop-cache experiment release-ready.

The app provides **Disconnect browser** in Claude details, including when the extension has been removed. It clears browser values and revokes the local connection without changing Claude sign-in or silently combining accounts. A still-running extension stops after the next host rejection, so an in-flight or next scheduled observation may still run; disconnect or disable it in Chrome for immediate browser-side stop. Reconnect preserves its saved polling deadline. The disconnect control shipped in version 0.1.10; the extension itself remains experimental and is not part of normal installation.

## Safety boundary

The released local/CLI acquisition path does not read token, cookie, credential, or Keychain contents. Its local Claude adapter decodes only the recognized usage-history, cached-utilization, account UUID, and organization UUID fields, applies file-size and symlink checks, and stores only normalized percentages, reset times, the reset-estimate marker, source, freshness, acquisition state, and one-way SHA-256 ownership fingerprints. Direct OAuth access and extraction of browser sessions are excluded from that path. The experimental opt-in extension above uses Chrome-managed same-origin requests without inspecting or transferring the session.

The opt-in **Claude Desktop** connection has a different, explicit consent scope:
it uses Desktop authentication in process memory to verify the account and read
usage, without exporting or persisting credentials. It is included in the normal
app but disabled until selected and authorized. The separate preview and headless
test entry points remain excluded from public builds.
See [Privacy](PRIVACY.md#opt-in-claude-desktop-connection)
for its exact protected reads, scheduling persistence and revocation behavior.

QuotaTempo does not route prompts, switch accounts, bypass quotas, record sessions, or silently infer unavailable provider data. Its only timing estimate is the visibly marked, non-chainable one-window Claude reset projection described above.

Provider subprocess input uses a bounded pipe with SIGPIPE suppression and a throwing write path, so an executable that exits before reading cannot terminate QuotaTempo. Timeout and app-exit cleanup terminate the discovered process tree, allow a short graceful-exit interval, and then kill any surviving descendants. Snapshot-save failures preserve the new normalized observation in memory and display a metadata-only write error instead of silently reverting to an older value.

V1 also does not issue provider directives such as `Use Claude today`, infer the user's task, or optimize provider selection.

## Contributing

Issues and pull requests are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before proposing a change. Never attach provider source files, credentials, tokens, cookies, prompts, transcripts, or personal quota values to a public issue.

## Built by Ishikawa Hidekazu

QuotaTempo is built and maintained by [Ishikawa Hidekazu](https://ishikawa.co/en/about/) as part of a small collection of reviewable tools for safer AI operations.

- [Why I built QuotaTempo](https://hidekazuishikawa.substack.com/p/i-got-tired-of-doing-mental-math?utm_source=github&utm_medium=readme&utm_campaign=entry_links) - the story behind it, on my newsletter The Forest Desk
- [public-source-extractor](https://github.com/Ishikawa-Hidekazu/public-source-extractor) - validate public URLs and turn them into reviewable Markdown or JSON
- [codex-healthkit](https://github.com/Ishikawa-Hidekazu/codex-healthkit) - create metadata-only local health reports for Codex installations
- [Explore all public projects](https://ishikawa.co/en/projects/)

## Design specification

See [docs/product-spec.md](docs/product-spec.md).

The live-adapter implementation and isolated Claude lifecycle are documented in [docs/live-adapter-mvp.md](docs/live-adapter-mvp.md).

Security and local-data boundaries are documented in [SECURITY.md](SECURITY.md) and [PRIVACY.md](PRIVACY.md). License, support, and update terms are in [LICENSE](LICENSE), [SUPPORT.md](SUPPORT.md), and [UPDATES.md](UPDATES.md).

QuotaTempo is independent software and is not affiliated with, endorsed by, or sponsored by OpenAI or Anthropic.
