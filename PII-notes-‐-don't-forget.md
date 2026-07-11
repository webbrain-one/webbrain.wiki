See: https://github.com/webbrain-one/webbrain/pull/340

Follow-up on the review: pushed a commit (https://github.com/webbrain-one/webbrain/commit/c8b412de47ff32fe7253656203402a8278e3dee5) addressing several items —

Fixed:

st.redaction.* settings strings translated into all 15 extension locales (both Chrome and Firefox trees) — they were shipping as untranslated English placeholders.
Settings copy now states plainly that redaction is fail-open (an unredactable screenshot is still sent, not blocked) and points to a local/offline model as the only actually-guaranteed-private setup.
New marketing-site FAQ entry (13 web locales) covering the same fail-open caveat, that page text isn't redacted by this setting, and a middle-ground option for underpowered machines (small local planner model + cloud vision with redaction on).
Cross-referenced the twin PII regexes (content/redaction-regions.js vs agent/screenshot-redaction.js) in comments so future edits to one prompt a check of the other.
<select> elements are now collected in the redaction content script, so the existing kind: 'select' branch in selectRedactionRegions is no longer dead code — dropdowns showing a chosen email/phone are redacted too.
Fixed a misleading content-script comment ("form values never leave their frame" undersold that matched PII text rides along in the payload, locally) and noted the match_about_blank/srcdoc iframe coverage gap.
Extracted Firefox's inline redaction-toggle wiring into initScreenshotRedactionToggle() to match Chrome's shape (was inline in one tree, a named function in the other).
Still open / not addressed here (flagged in review, left for a follow-up):

Fail-open on freshly-navigated pages: the redaction content script runs at document_idle; a screenshot taken right after navigation (common in agent loops), on PDFs, or on restricted pages will find no listener and _redactScreenshotDataUrl silently returns the unredacted image. Only documented so far, not changed in behavior.
TOCTOU between capture and region collection: regions are collected after the screenshot pixels are already captured, so scrolling/re-rendering in between can misalign the blur boxes.
Saved-file inconsistency: the viewport screenshot tool redacts before the args.save download, so a locally-saved screenshot comes out pixelated, while full-page/media-localization paths deliberately keep the raw file unredacted. Not reconciled.
Over-redaction on verify screenshots: SENSITIVE_INPUT_TYPES includes generic text/number/url and the phone heuristic matches dates/order numbers, so with the toggle on, verification screenshots blur the very field the agent just filled. redactTextInputs: false plumbing exists but nothing exposes it in settings.
Two extra lossy JPEG re-encodes per redacted screenshot (pixelateDataUrl at q=0.92, then a second _compressJpegToByteCeiling pass) — not addressed, just noted as a quality tradeoff.
Password values still sent as plain text to the model via read_page (cdp-client.js form serialization includes value for every input, no type filter) and verify_form (skips hidden/submit but not password) — this is a text-side gap outside this PR's screenshot-only scope, but worth its own fix.
The dist/*.zip deletions in this diff are unrelated housekeeping riding along from an earlier "deleted dist" commit — muddies the diff stats but isn't new. PR description is still empty; a summary + issue link would help reviewers.