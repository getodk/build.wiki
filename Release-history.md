_Note:_ There is a version designation on the splash screen of Build, and a different semver number for the offline application builds. The goal is to release 1.0 real soon, and that'll sync up the two numbers.

# 2017/04 (0.95 splash, 0.3.0 designation) [in pre-release]

## New features
- [Offline Build] Open multiple forms in multiple windows! Open/New/Save As now load your new form instance in a new window, so you can work on more than one form at the same time.
- Freeform language options: you can name your languages whatever you want.
    - Also, Build will now remember your display language and restore it when saving/opening a form.
- You can now hold shift or ctrl/cmd (win/mac) to select multiple questions at once and move them around together.
- In general, dragging should be less twitchy than before.
- You can now drag questions between two ODK Build documents open in different windows!
    - Hold ctrl (win) or option (mac) while doing so to clone the questions to the new document rather than move them.
    - Note: In IE/Edge, questions will always clone.
    - If you have a common set of questions that are used across many forms, you can use this to author them once and then copy them to where they need to go.
    - Or if you have really gigantic forms you can author them in pieces and assemble them near the end to make it more manageable.
- New help pane gives more help and information than before.
    - For instance, for years now it's been possible to use ${syntax} in labels and hints to reference other answers; that's now explained.
- Advanced section stays open when you switch between controls.
- Range/length/count options can now be open-ended: if you only fill in a min or a max it will only enforce that side.
- Basic defaults for Choose One/Select Many mean they are no longer red when created.
- Warning about saving your current work only appears when it needs to.

## Performance improvements
- General performance improvements increase large-form performance by ~100x.
- IE-specific improvements should have an even greater impact.
- Elimination of most image content should help low-bandwidth users immensely.

## Bug fixes
- #91: Translations menu language options now correctly restored on form load.
- Generally better handling of updating the properties pane when eg creating new forms.
- #60/#63: More consistent form title updating on Save As.

# 2016/11 (0.90 splash, 0.2.0 designation)

## General changes
- [Offline Build] Upgrade the framework from `node-webkit 0.12` to `nwjs 0.18` (security, performance updates).
- Removed interface items that weren't supported (branch; help menu).

## New features
- Added support for exporting to XLSForm-compliant `.xlsx` files (`File` > `Export to XLSForm`).
- Added support for uploading forms to ODK Aggregate on GAE.
- Added UI to allow changing the form name (`Settings` > `Form Properties`).
- Added Date/Time and Time control types.
- Added more data kind types for Date/Time: Full Date and Time, Full Date, Year and Month, and Year.
- Added more Metadata options: Today, Username, Subscriber ID, SIM Serial, and Phone Number.
- Added `geotrace` (GPS path) and `geoshape` (GPS polygon) options to Location.
- Added more appearance types for Location: Show Map (GPS) and Manual (No GPS).
- Added more appearance types for Select One/Many: Minimal (spinner), Table, Horizontal Layout.
- Added easy constraint builder for checking the number of responses on a Select Many question (Response Count).

## Bug fixes
- Fix #36: use the correct field to populate constraint messages.
- Fix #28: prevent the first data name character from being numeric.
- Fix #9: Looped groups that are marked as Display on One Screen (field list) should export better for Collect.
- Fix #29: Disallow Display on One Screen (field list) groups from containing groups.
- Fix #5: Improve validation for: uniqueness of data names (now checks all fields rather than just the sibling fields); require underlying values for options; check validity of underlying values; check that Select One/Many questions have at least one option.
- Fix interactivity issues when the window was too small.
- Warn if relevance logic is used with a Display on One Screen (field list) group (won't update if it depends on other fields within the same group).
