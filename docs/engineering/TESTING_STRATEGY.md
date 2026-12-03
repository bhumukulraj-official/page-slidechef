# Testing and acceptance — SlideChef

Status: **cases defined; execution not yet recorded**. Use approved synthetic lines, fonts and template assets. Every case needs fixture, environment, result, timestamp, reviewer and sanitized evidence.

## Feature acceptance cases

| ID | Feature | Pass case | Fail case |
|---|---|---|---|
| SC-F1-P / SC-F1-F | Line intake | **Pass:** up to ten accepted lines create one ordered slide per line with exact text. | **Fail:** the 11th line, overlong line or blank-line rule violation leaves the prior draft unchanged with line errors and no silent truncation; worker/anonymous cannot edit; cross-operator access is denied. |
| SC-F2-P / SC-F2-F | Fixed template render | **Pass:** the approved template/dimensions/fonts render exactly one slide per line in order with version metadata. | **Fail:** font/asset/render failure leaves the prior saved render unchanged; no extra template/image/text appears; worker cannot change template/fonts; cross-operator render is denied. |
| SC-F3-P / SC-F3-F | Edit slide text | **Pass:** the operator edits a slide and saves exact text/order as a new version. | **Fail:** overflow beyond SC-03 or stale version leaves prior text/render unchanged; no silent truncation/addition occurs; worker/anonymous cannot edit; cross-operator access is denied. |
| SC-F4-P / SC-F4-F | PNG/PDF export | **Pass:** the saved version produces one PNG per slide plus a PDF in the same order/dimensions with a complete export ID. | **Fail:** no saved render is a true empty state; partial/failed export is not presented as complete and leaves the carousel unchanged; anonymous/cross-operator export is denied; re-export does not duplicate the batch. |

## Mapping, overflow and fidelity checks

- Verify every transition in `PILOT_SPEC.md` §"State and action rules", including template/font changes, re-render and failed export.
- Test one/ten/eleven lines, blank lines, long words, punctuation, emoji/Unicode and the approved wrapping/overflow rule.
- Compare PNG and PDF slide count, order, dimensions, fonts and text against the saved version; verify asset/font licenses.
- Simulate a missing PNG/PDF during export and confirm the batch is failed/retryable, not complete.

## Security and operational checks

- Anonymous/cross-operator users cannot read carousels, slides, renders or exports; worker cannot edit text/templates.
- Carousel content is absent from logs/public URLs; retention and asset ownership are verified.
- Staging smoke, backup restore and one representative line/render/edit/export verification are recorded before M3.

## Release gate / evidence register

No unresolved critical/high security, cross-operator access, content-integrity, export-completeness or data-loss defect is accepted. The operator approves F1–F4, line/template/overflow/export/asset rules and exclusions. All current results are **NOT RUN**.

| Evidence item | Required record |
|---|---|
| Test execution | Test ID, fixture ID, environment, result, timestamp and reviewer |
| Render evidence | Line/slide mapping, template/font version and overflow result |
| Export evidence | Export ID, PNG/PDF count/order/dimensions and completeness/retry |
| Handover | Accepted limitations, asset/retention owner and client signatory |
