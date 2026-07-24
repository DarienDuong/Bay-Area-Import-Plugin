# Platform Notes

Read this only when the local print UI differs from the default viewer or needs platform-specific wording.

## Batch location

Use the file paths returned by `$amazon-download-fnsku-labels`. Its default workspace batch folder is `FNSKU labels/current/` relative to the downloader's current workspace. Do not substitute a legacy project `downloads` folder or Chrome Downloads unless the user explicitly identifies those files as the batch.

## macOS

- Preview normally exposes a printer picker and a Scale field; set Scale to `100%`.
- Keep any `Scale to Fit` option disabled.

## Windows

- Edge, Adobe Acrobat, and system dialogs may call the setting `Actual Size` or `100%`.
- Disable `Fit`, `Shrink oversized pages`, or other automatic scaling.

## Failure handling

- If no unambiguous current batch can be resolved, ask the user for the exact PDF paths or label folder.
- If the available-printer list does not make the target clear, ask the user to choose an installed printer.
- If the viewer does not expose a reliable actual-size control, stop before submission and report the blocker.
