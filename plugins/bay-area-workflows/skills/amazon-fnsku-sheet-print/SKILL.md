---
name: amazon-fnsku-sheet-print
description: Prepare and print Amazon FNSKU labels from shipment spreadsheets, CSV/XLSX files, pasted SKU/quantity lines, or an existing current label batch. Use when Codex must extract or validate seller SKU quantities, coordinate with $amazon-download-fnsku-labels, find that skill's saved current-run PDFs, and print them at actual size to a user-selected available printer.
---

# Amazon FNSKU Label Print

Use this skill for input preparation and physical printing. Use `$amazon-download-fnsku-labels` for every Seller Central interaction and for creating or collecting label PDFs. Do not duplicate, replace, or modify the downloader's Seller Central workflow.

## Accept input flexibly

Accept any of the following:

- A shipment spreadsheet, CSV, or XLSX file.
- Pasted `SKU,quantity` or `SKU\tquantity` lines.
- A plain-text/CSV file containing SKU and quantity pairs.
- A user-supplied list of seller SKUs, with quantity `1` only when the user omits it.
- An existing label batch when the user asks only to print, reprint, or inspect labels.

For a known shipment-sheet layout, treat column `A` as seller SKU and column `H` as quantity. Otherwise, inspect headers and sample rows, then use an unambiguous SKU and quantity pair. Honor an explicit column mapping from the user. If the mapping is ambiguous or a selected row has a missing SKU or invalid quantity, stop and ask; do not infer from unrelated columns.

Trim only surrounding SKU whitespace. Ignore blank rows. Require quantities to be positive whole numbers. Preserve input order and use only the user-selected rows/SKUs; never add nearby rows.

## Choose the operation

1. If the user requests fresh labels, normalize the requested rows to `SKU,quantity` and hand them to `$amazon-download-fnsku-labels`. Use its default download-only behavior unless the user explicitly requests physical printing in this task.
2. If the user requests printing/reprinting only, use the supplied PDF paths or identify the current batch as described below. Do not contact Seller Central or create fresh labels.
3. Before physical printing, obtain explicit confirmation that the loaded stock matches the label paper/layout in the PDFs. Never scale an Amazon label PDF.

## Handoff and current-batch discovery

Treat the downloader's completion result as authoritative. Record its rows marked `downloaded` and use the reported copied workspace paths as the print batch. The expected default output location is `FNSKU labels/current/` relative to the downloader's current workspace, with filenames such as `<seller-SKU>--<quantity>-labels.pdf`.

When paths are not explicitly reported, infer the batch in this order:

1. The downloader's result table, task context, or explicitly supplied workspace/output path.
2. The `FNSKU labels/current/` folder in the downloader's stated current workspace.
3. A user-specified label folder.

Inspect only completed `.pdf` files in the resolved folder. Do not use an old `amazon-label-printer/downloads` convention, count arbitrary newest files in Chrome Downloads, or assume one PDF per SKU: the downloader can legitimately create a combined PDF or leave an unmatched file requiring review. If the current-run files cannot be distinguished from prior files, ask the user to identify them or rerun the download workflow; never guess based only on filenames or visual ordering.

For an existing batch, show the candidate paths and ask the user to confirm the exact files whenever the folder contains files not clearly tied to the requested run.

## Print safely

Use Computer Use for the operating-system print UI. Print only the confirmed current-batch PDFs.

1. Select the printer requested by the user. If none is named, inspect the available printers in the print dialog and use the visible system default only when it is unambiguous; otherwise ask the user which installed printer to use. Never assume `Brother MFC-L2690DW`.
2. Confirm the printer name in the dialog immediately before submission.
3. Set `100%`, `Actual Size`, or the equivalent. Disable `Fit`, `Fit to Page`, `Scale to Fit`, `Shrink oversized pages`, and all automatic scaling.
4. Print the complete document for each confirmed PDF (or submit the confirmed multi-file selection only if the UI makes every file and setting visible).
5. Verify each print submission when the viewer or print queue exposes a reliable status. If the UI cannot expose an actual-size control or the selected printer changes, stop and report the blocker rather than guessing.

## Report

Report the normalized SKU/quantity input when one was used, the downloader status for every requested SKU, the exact PDFs selected for printing, the chosen printer, actual-size setting, and every print submission or blocker. Keep source files in place; do not delete Chrome Downloads files or the downloader's current-batch PDFs.
