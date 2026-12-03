# Changelog — local_aiconnecthvp

## [1.1.2] — 2026-12-03

- Security: requires the AI Connect core 2.2.15 — during a licence-server outage the Pro tools stay on only for a key validated for this add-on in the last 72 hours; AICONNECT_EDITION=pro works only together with AICONNECT_TEST_SERVER=1 on test servers.

### Security
- **Activity and content-bank tools now run Moodle's own course-entry check first (SEC-25).**
  Every tool that takes an `h5pactivityid` checks, like `mod/h5pactivity/view.php`
  (`require_login($course, true, $cm)`), that the acting user can enter the course and see the
  activity (hidden = "not found"). Content-bank tools on a course content bank and
  `createH5PActivity` / `createContentBankItem` / `listContentBankItems` check course entry first,
  like `contentbank/index.php`. Before, a teacher whose enrolment was suspended kept his role and
  could still manage H5P content.

## [1.1.1] — 2026-11-20

### Security
- **The agent can no longer approve its own deletion.** `deleteContent`,
  `deleteUserAttempt`, `resetAllAttempts`, `deleteContentBankItem` and
  `deleteLibrary` used an agent-side `confirm=true` flag; they now go through
  the core user confirmation flow (core 2.2.7, `user-confirm-v1`): HTTP 202 and
  a sentence with the activity / user / item name, run only after the user
  confirms on the AI actions page. The `confirm` argument is gone from the
  schema. Requires AI Connect for Moodle 2.2.7; on an older core these tools
  refuse (`core_update_required`).

## [1.1.0] — 2026-11-19

### Added (Deep Research round 2026-11-19)
- 21 new tools (25 in total): generateContent (build + deploy an H5P package from a content type and its
  parameters), getContentTypeSchema, updateGradingSettings, updateDisplayOptions, updateContentVisibility,
  moveContentToSection, deleteContent, getActivityGradeReport, deleteUserAttempt, resetAllAttempts,
  content bank (listContentBankItems, createContentBankItem, renameContentBankItem, copyContentBankItem,
  setContentBankVisibility, deleteContentBankItem) and library admin (listLibraries, getLibraryDetails,
  enableLibrary, disableLibrary, deleteLibrary).
- Destructive tools return a preview and run only with confirm=true.

### Changed
- createContent / updateContent / duplicateContent now go through Moodle's own create_module,
  update_moduleinfo and duplicate_module: grade item, events, calendar and completion are created
  correctly; duplicates can go to another section.
- Packages are validated and deployed by core_h5p on import; validation errors are returned.

### Removed
- uploadMediaAsset: it wrote to a file area mod_h5pactivity never serves, so the files were unusable.

## [1.0.1] — 2026-11-10

### Security
- `importContent` / `uploadMediaAsset`: downloads go through Moodle's `\curl`
  (host/port checked on every redirect hop) with a 60 s timeout and the
  course's upload size limit (`get_user_max_upload_file_size`), instead of
  `download_file_content()` (no size cap, 300 s timeout).
- `importContent` only accepts an .h5p (ZIP) package; `uploadMediaAsset` only
  accepts image/audio/video media by extension **and** sniffed content type
  (SVG and scripts refused).
- Explicit `moodle/course:manageactivities` check in the module context for
  import/upload, and `mod/h5pactivity:addinstance` for `duplicateContent`
  (which now also respects the course upload limit).
