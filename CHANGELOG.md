# Changelog

Versions follow `<Umbraco major>.<minor>.<patch>`. One tag ships the 17 and 18 lines. A tag v19.* ships the 19 line only.

## Unreleased

## 19.0.0

First stable release of line 19, built and tested against Umbraco 19.0.0 and Umbraco Automate 19.0.0. Line 19 only; 17 and 18 are unchanged.

- Floors are Umbraco CMS 19.0.0 and Automate 19.0.0 (`[19.0.0, 20.0.0)` for both), on .NET 11.
- The Marketplace listing now includes line 19, and the "not yet verified" label is gone.
- Find content by Jira key is tested against Umbraco Search on 19.0.0, and the credential isolation scan passes on Automate 19.0.0 with the same pinned consumers.

## 19.0.0-rc.2

Second release candidate of the 19 line. Built against Umbraco 19.0.0-rc1, not yet verified on 19 stable.

- Duplicate protection: Create Jira issue only reuses an issue that the connection's own Jira account created with the dedupe label already on it, and Add comment only reuses a comment written by that account. Before, an issue or comment carrying a copy of the marker could be returned as the earlier run's. When a match is found it reads that issue's history (or the account's identity, for comments), so it costs a few extra Jira reads.
- Markdown comments and descriptions: long text with many line breaks converts in linear time (it was quadratic).
- Find content by Jira key on 19: the search runs in the default language. A culture-variant node with no default-language version is not counted, so it cannot be found and does not count as a duplicate.
- Sample gitleaks rules (`eng/gitleaks-jira-credentials.toml`): the JSON rule now also catches a token in a second or later named entry and in colon-joined keys (`"Umbraco:Automate:Jira:Credentials": …`, `"Credentials:<name>": …`, `"<name>:ApiToken": …`). Copy the updated rule into your site's `.gitleaks.toml`.
- Build: CI pins the .NET SDK of each line, so lines 17 and 18 build on the 10 SDK even where a newer SDK is installed. No change for users.

## 18.0.1

Ships 18.0.1 and 17.0.1.

- Lines 17 and 18 need Umbraco CMS 17.8.2 or 18.3.2 or later (was 17.8.0 and 18.3.0). Those versions fix GHSA-348f-9mg8-rhv4, where member property values could be read through the Examine members index. This package does not use that index; the floor only stops it being installed next to an unpatched CMS. Upgrading does not clean an existing index: after upgrading the CMS, rebuild the Members index (Settings, Examine Management).
- Duplicate protection: Create Jira issue only reuses an issue that the connection's own Jira account created with the dedupe label already on it, and Add comment only reuses a comment written by that account. Before, an issue or comment carrying a copy of the marker could be returned as the earlier run's. When a match is found it reads that issue's history (or the account's identity, for comments), so it costs a few extra Jira reads.
- Markdown comments and descriptions: long text with many line breaks converts in linear time (it was quadratic).
- Sample gitleaks rules (`eng/gitleaks-jira-credentials.toml`): the JSON rule now also catches a token in a second or later named entry and in colon-joined keys (`"Umbraco:Automate:Jira:Credentials": …`, `"Credentials:<name>": …`, `"<name>:ApiToken": …`). Copy the updated rule into your site's `.gitleaks.toml`.
- Credential helper contract 1.0.3: test scope for Automate 19. No change for users.
- Build: CI pins the .NET SDK of each line, so lines 17 and 18 build on the 10 SDK even where a newer SDK is installed. No change for users.

## 19.0.0-rc.1

Release candidate of the 19 line. Built against Umbraco 19.0.0-rc1, not yet verified on 19 stable.

- New 19 line for Umbraco CMS 19 and Umbraco Automate 19 (release candidates) on .NET 11. Lines 17 and 18 are unchanged.
- Find content by Jira key uses Umbraco Search's draft content index on 19 (Examine is gone from Umbraco 19). The index only proposes candidates; the exact value check and the duplicate rule decide, as before. Members-only pages are still counted. If more than 2000 nodes look like the key, the step fails rather than guess. After upgrading a site, rebuild the Umbraco Search indexes.
- The comment and issue format settings use the single-choice dropdown (`Umb.PropertyEditorUi.Dropdown.Single`) on 19, where the plain dropdown is always multi-select.

## 18.0.0

First stable release. The package code is the same as `18.0.0-beta.1`; this release adds what the live check on a site against Jira Cloud found.

- Checked live: form submission to a Jira issue, hostile text kept literal, an unknown issue type (lists the valid types), a rejected token (no retry), a response lost after Jira created the issue (the retry returns the same issue), Replay with a Dedupe key, configuration isolation (Automate refuses to resolve the credential key in other steps), a search of logs, database, exports and run data for the token (none found), and real Jira Cloud webhook deliveries (issue updated with a status change, comment created) through the signature check into Read Jira webhook event. Line 18 ran all of these; line 17 ran Validate, Create Jira issue and the real webhook deliveries.
- New package icon (an issue card with an arrow, in Umbraco navy and pink), Marketplace screenshots, and a Quick start at the top of the README.
- README: the Forms triggers need the workspace service account to have the Forms section; form fields bind as `${ trigger.fields.<alias> }`; set Error behaviour to Retry, because new steps start on Terminate; Replay starts a new run, so set a Dedupe key to make it return the same issue; Automate can mark a run Failed after a later attempt of the step succeeded.

## 18.0.0-beta.1

- Connection `community.jira.cloud` on package-owned credentials (`Umbraco:Automate:Jira:Credentials:{name}`), with Validate warnings for classic tokens, admin accounts and committed credentials.
- Actions: Create Jira issue and Add Jira comment (retry-safe duplicate protection), Transition Jira issue, Read Jira webhook event, Find content by Jira key.
- Webhook authenticator `community.jira.signature`: `X-Hub-Signature` HMAC-SHA256, timestamp window, replay check.
- Plain text, Markdown and ADF JSON input, all through an ADF allow-list.
- Names and messages from Jira are cleaned of control and text-direction characters.
- `appsettings` schema for `Umbraco:Automate:Jira`.
