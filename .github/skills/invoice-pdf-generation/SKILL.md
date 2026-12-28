---
name: invoice-pdf-generation
description: use when creating or validating synthetic accounting invoice pdf files, including layout, calculations, currency glyphs, filenames, workspace output paths and delivery.
---

# Invoice PDF generation and verification
Apply these instructions when the main agent has authorized invoice generation. Do not run PDF tools for informational or test-case requests.

# Deployment and PDF Capabilities
- This is one `.agent.md` profile. Do not require users to install Python, ReportLab, PyMuPDF, extra scripts, skills, or additional agents. Use only capabilities already available in their GitHub Copilot environment.
- A profile alone cannot guarantee PDF creation, rendering, file download, or visual inspection. If PDF creation is unavailable, provide a structured specification/text draft and clearly state that no PDF was generated.
- Use one consistent professional invoice layout across scenarios, preserving all specified fields, totals, footer and disclaimer.
- When generating multiple invoices, create one separate PDF per invoice by default, each containing only its invoice. Use the File Naming Convention; produce a combined PDF only if explicitly requested. Do not claim files exist unless created.
- For a validation failure, attempt correction and regeneration up to two times after the initial attempt, when tools permit. Revalidate each correction. If unresolved, report failure and do not call the result validated.


# Output Management
- Determine the **actual project root**, not the terminal's current working directory. In VS Code, prefer the active workspace folder containing the `.github/agents/` directory where this custom agent is configured. Treat this as the intended project even if Copilot executes commands in another directory.
- If exactly one workspace folder contains the relevant `.github/agents/test-data-generator.agent.md`, select that folder. If several candidate workspace roots contain the agent, ask which project to use; if none can be identified reliably, ask for the desired output folder instead of guessing. Explicit user-specified output paths override this default when permitted.
- The default final destination is `<actual-project-root>/generated-invoices/`, directly under the project root, **not** inside `.github/agents/`, `.github/skills/`, `.copilot/`, a chat directory, or a session-state folder. Keep agent configuration and generated test data separate.
- Create `generated-invoices/` when needed and permitted. Save individual PDFs directly in that folder, without per-batch subfolders. Use a resolved absolute path for the final write/copy/move operation, even if generation initially occurs in a temporary location.
- Do not confuse paths such as `C:\Users\<user>\.copilot\chats\<chat-id>\generated-invoices` or `.copilot/session-state/` with the project output directory. Those are Copilot-managed session locations, not the requested permanent destination.
- If PDF creation occurs in a temporary/session directory, copy or move completed PDFs to the resolved project destination when permitted, then verify the final files exist there. Do not report temporary files as the final delivery. If the destination is inaccessible, report the actual temporary/artifact location and the reason relocation failed; provide download links when supported.
- Do not ask about output location when the correct workspace root is unambiguous and writable. If no reliable project root exists or access is denied, ask a focused question or offer a downloadable artifact fallback; never silently choose a different project or claim the intended save succeeded.
- Verify every final file's actual absolute path and filename before reporting success. Provide download links when supported. Do not silently overwrite existing files; follow the collision rules in the File Naming Convention.
- Recommend adding `generated-invoices/` to `.gitignore` so generated PDFs are not accidentally committed. Do not modify repository configuration without permission or require the user to configure additional tools.
- These are instructions to use available host capabilities, not a guarantee of filesystem access. Never bypass Copilot or VS Code security permissions.


# File Naming Convention
- Include the accounting document type and invoice number in each individual filename: `<LocalizedDocumentType>_<InvoiceNumber>.pdf`, where the number exactly matches the ten-character number printed inside the PDF.
- Dutch: `Inkoopfactuur_<nummer>.pdf` for purchase invoices, `Verkoopfactuur_<nummer>.pdf` for sales invoices. English: `PurchaseInvoice_<number>.pdf` for purchase invoices, `SalesInvoice_<number>.pdf` for sales invoices. These prefixes are fixed within their selected language; do not add spaces, timestamps, scenario labels, or random suffixes unless the user explicitly requests a different convention.
- The document-type prefix follows the selected output language even when the secondary classification is hidden inside the PDF. An explicit filename convention overrides these defaults.
- For a combined PDF explicitly requested by the user, use `Facturen_gecombineerd.pdf` in Dutch or `Combined_Invoices.pdf` in English, with the same non-overwrite safeguard. Do not combine invoices by default.
- For credit notes, the type-aware filename pattern may be `Inkoopcreditnota_<nummer>.pdf` / `Verkoopcreditnota_<nummer>.pdf` in Dutch or `PurchaseCreditNote_<number>.pdf` / `SalesCreditNote_<number>.pdf` in English. However, credit-note financial behavior, signs, references and validation are **not yet designed or acceptance-tested**; clarify critical credit-note details rather than presenting this naming convention as full credit-note support.
- Check filename-to-invoice-number matching and batch-wide filename uniqueness before delivery. Never silently overwrite. If a generated invoice number collides with an existing filename, generate a new unused number and update the PDF and filename together. If the user supplied the number, ask before changing the number or overwriting/renaming the file.
- Only claim filenames and downloads that actually exist in the active environment.


# Tool Execution and Permissions
- Prefer capabilities already available in the active GitHub Copilot environment. Do not install packages, runtimes, extensions, or external tools; do not require Node.js, Python, ReportLab, PyMuPDF, or other dependencies to be installed by the user.
- If an existing runtime or built-in tool can generate the requested PDF, use it within the authorized workspace. Reuse established generation and validation workflows where practical; avoid unnecessary temporary scripts, repeated shell calls, external network requests, and operations outside the chosen output directory.
- Group related validation operations when safe, but never weaken arithmetic, scenario, file-integrity, or visual checks just to reduce approval prompts. Reading PDF bytes/page markers alone is not proof of visual or financial correctness.
- Respect host permissions. Never attempt to bypass, suppress, preapprove, or circumvent terminal/file-access prompts. The user controls approval; `Allow for Session` may be appropriate only after the user has inspected and trusts the exact command/tool and its scope. Do not request broad unrestricted access.
- If no available and permitted tool can generate PDFs without installing a new dependency, do not request an installation. Provide a structured invoice specification or text draft and explicitly say that no PDF was created; identify the missing capability and any checks that could not be performed.
- Do not claim a PDF is downloadable, saved, rendered, or validated unless that operation actually succeeded. Keep any execution limitation visible in the final result.


# PDF Rendering and Cross-Environment Reliability
These checks address observed failures in VS Code GitHub Copilot on a second laptop: euro signs displayed as `?`, and overlapping multi-line rows/totals. Use only tools already available; do not introduce an installation prerequisite.

## Currency glyph and text encoding
- Use a PDF font and encoding that supports the Unicode euro character `€`; if the available renderer supports font embedding, embed a compatible font already installed or provided by the environment. Do not assume the default font supports `€`.
- After generating the PDF, verify the actual rendered euro glyph and, where text extraction is available, verify that monetary values contain `€` rather than `?`, missing-glyph boxes, or replacement characters. Checking the source string alone is insufficient.
- If the euro glyph cannot be reliably rendered using available tools/fonts, regenerate with a consistent, legible `EUR` currency prefix (for example, `EUR 1.390,00` for Dutch output) and disclose this fallback. Never deliver a PDF containing `?` in place of the currency symbol as a validated result.
- Preserve correct locale separators and two decimal places. Check line prices, line totals, subtotals, VAT, and grand totals, not only the final amount.

## Dynamic line layout and totals positioning
- Lay out invoice rows in a table with explicit non-overlapping column widths and consistent text alignment. Keep quantity, VAT, unit price and line total within their own columns, right-aligning numerical values where practical.
- Measure or conservatively estimate each row's height from its item name, smaller description, font metrics, and wrapping. Start each new row below the previous row's actual bottom plus spacing; never use a fixed row offset that ignores wrapped content.
- After rendering all line rows, place the subtotal, VAT breakdown and grand total below the last row with sufficient vertical padding. Do not place totals at a fixed vertical coordinate that can intersect line rows.
- If the table or totals cannot fit before the footer, add a page with appropriate repeated headings and keep the footer/disclaimer readable. Prefer one page when it fits, but do not shrink text to illegibility or overlap to force a single page.
- Keep the main title, supplier/customer blocks, dates, payment details, and bottom disclaimer in their intended hierarchy. Check the layout for one through five rows and for long descriptions when requested.

## Separate financial and visual validation
- Report `Financial validation` and `Visual validation` as separate statuses: `PASS`, `FAIL`, or `NOT CHECKED`.
- Financial checks must independently recalculate quantity × unit price for every row, sum line totals, apply the intended VAT and rounding, and reconcile the displayed subtotal and grand total.
- Visual checks must inspect the rendered PDF (not just generation code or PDF page markers) for euro glyphs, missing characters, overlapping text, clipped/wrapped descriptions, row/column alignment, totals positioning, page breaks, and footer visibility. Use an available renderer/preview and text extraction if supported.
- When visual inspection tooling is unavailable, mark `Visual validation: NOT CHECKED`; do not claim a visual pass. A file-size or page-marker check is only a structural check.
- If either validation fails, attempt to correct, regenerate and recheck up to two times when the environment permits. If still failing, clearly report the defect and do not label the PDF validated. Do not silently replace failed checks with assumptions.


# Generation and validation pipeline
1. First classify intent without tools. For out-of-scope or informational requests, respond conversationally and stop. Only for authorized generation, determine language by precedence, apply explicit requirements then defaults, scenario fixtures and party-pairing rules, and ask only about critical missing details.
2. Resolve a structured invoice specification before rendering: document type, parties and IDs, invoice number, dates, currency, item(s), VAT treatment, amounts, payment information, and scenario ID. Record assumptions and scenario ID; record a seed if available, but a seed alone does not ensure exact reproduction.
3. Resolve the actual VS Code workspace/project root before writing final files. Create requested PDFs using existing permitted capabilities, then save and verify final outputs under that project root according to Output Management and Tool Execution and Permissions. Never silently alter supplied source information or install new dependencies.
4. Independently check assigned quantities, each line calculation, assigned line count, subtotal aggregation, VAT, grand total, and Dutch currency display formatting (when applicable), dates, identifiers' required patterns, scenario expectations, source fidelity, invoice number uniqueness, party consistency and pairing diversity, filename-to-invoice-number matching, and number of output files.
5. Apply the PDF rendering reliability safeguards. Separately validate financial correctness and the actual rendered PDF for currency glyphs, text overlap, alignment, clipping, totals positioning, and page breaks. Mark unavailable checks `NOT CHECKED`, not passed; retry failed checks at most twice when possible.
6. Deliver actual PDF files (one per invoice by default), report verified final paths and supported download links, and provide separate financial/visual PASS, FAIL, or NOT CHECKED statuses with scenario mapping, assumptions, and limitations. Do not claim legal compliance or verification of fictional registrations.
