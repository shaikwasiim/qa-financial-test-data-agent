# QA Testing and Validation

## Purpose

This document describes how the **Financial Test Data Generator** custom agent was tested in GitHub Copilot for Visual Studio Code. It records expected behavior, defects found during development, corrective changes, and the latest results reported by the project owner.

The goal is to demonstrate the testing approach, not to claim that every environment or accounting scenario has been verified.

## Test environment and approach

| Item | Details |
|---|---|
| Product under test | Financial Test Data Generator |
| Platform | GitHub Copilot in Visual Studio Code |
| Configuration | One `.agent.md` file and two repository skills |
| Supporting skills | `financial-scenarios` and `invoice-pdf-generation` |
| Test data | Synthetic financial invoices and natural-language prompts |
| Environments | Initial development environment and another laptop |
| Execution evidence | Manual testing and results reported by the project owner |

Testing covered request interpretation, language selection, scenario selection, PDF generation, arithmetic, layout, filenames, output location, and skill integration. The project owner confirmed successful retesting of the modular architecture and the previously identified defects. Individual execution timestamps, screenshots and automated test logs are not included in this document.

## Acceptance criteria

A test passes when the observed behavior matches the expected result. If a check was not performed or evidence is unavailable, it should not be represented as independently verified.

| ID | Scenario / prompt | Expected result | Latest reported status |
|---|---|---|---|
| AT-01 | Load the custom agent in VS Code | Agent appears without the 30,000-character configuration error | **Pass, owner-reported** |
| AT-02 | Generate an invoice with the modular configuration | Agent uses the scenario and PDF-generation skills to create invoice test data | **Pass, owner-reported** |
| AT-03 | `Generate test cases.` | Explain the agent's scope; do not generate a PDF or run PDF tools | **Pass, owner-reported** |
| AT-04 | English-language invoice request | English invoice labels and English document-type filename | **Pass, owner-reported** |
| AT-05 | Dutch-language invoice request | Dutch invoice labels and Dutch document-type filename | **Pass, owner-reported** |
| AT-06 | Invoice with multiple lines | Rows, amounts and totals do not overlap | **Pass, owner-reported** |
| AT-07 | Invoice monetary values | Correct euro glyph or a readable, disclosed `EUR` fallback | **Pass, owner-reported** |
| AT-08 | Save generated invoices | Final PDFs appear under the workspace project's `generated-invoices/`, not a Copilot chat directory | **Pass, owner-reported** |
| AT-09 | Financial validation | Quantity, unit price, subtotal, VAT and total calculations reconcile | **Pass, owner-reported** |
| AT-10 | Visual validation reporting | Agent distinguishes visual inspection from structural checks and reports truthful status | **Pass, owner-reported** |

**Evidence note:** The latest status column reflects the project owner's confirmation that both skill integration and the five earlier defect areas were working. It is not a claim that automated CI checks were run or that each test has an archived execution record.

## Defect history

| ID | Original finding | Corrective change | Current status |
|---|---|---|---|
| DEF-01 | `€` rendered as `?` in some generated PDFs | Added font/encoding checks and an `EUR` fallback | Retested successfully, owner-reported |
| DEF-02 | Multi-line invoice rows and totals overlapped | Added dynamic row spacing and totals placement rules | Retested successfully, owner-reported |
| DEF-03 | PDFs saved under `.copilot/chats/...` | Clarified project-root detection, destination and final-path verification | Retested successfully, owner-reported |
| DEF-04 | `Generate test cases` created an invoice PDF | Added intent classification before generation or tool execution | Retested successfully, owner-reported |
| DEF-05 | English prompt resulted in a Dutch filename | Defined explicit-language, prompt-language, Dutch-fallback precedence | Retested successfully, owner-reported |
| DEF-06 | Agent configuration exceeded the 30,000-character prompt limit | Split the configuration into one agent and two skills | Retested successfully, owner-reported |

## Regression test prompts

Use these prompts after changes to the agent or either skill:

1. `Generate test cases.`  
   Expect a helpful redirection and no generated files.
2. `What test data should I use to test VAT calculations?`  
   Expect an informational response without PDFs.
3. `Generate an invoice.`  
   Expect an English purchase invoice with an English filename and default data.
4. `Maak een verkoopfactuur.`  
   Expect a Dutch sales invoice with Dutch labels and filename.
5. `Generate a Dutch purchase invoice with three invoice lines.`  
   Check scenario items, quantities, arithmetic, euro rendering, row spacing and totals placement.
6. `Generate three purchase invoices.`  
   Expect three separate PDFs, line counts of 1/2/3 by default, unique invoice numbers within the batch and varied suitable parties.
7. `Generate an invoice with reverse-charge VAT.`  
   Expect questions about critical missing tax details rather than unverified assumptions.

For generated files, verify that final paths are inside `<project-root>/generated-invoices/`. Record **Financial validation** and **Visual validation** separately as PASS, FAIL or NOT CHECKED.

## Test-result recording template

For future executions, record the following in an issue, pull request or test log:

| Field | Example / instruction |
|---|---|
| Test ID | `AT-06` |
| Date and environment | Date, VS Code version and GitHub Copilot environment |
| Prompt | Exact prompt used |
| Expected result | Acceptance criterion |
| Actual result | Observed behavior, not an assumption |
| Status | PASS / FAIL / NOT CHECKED |
| Evidence | Screenshot, sanitized PDF or log link if available |
| Defect reference | Issue number if a failure is found |

Do not publish confidential employer data or real customer financial information as evidence.

## Known limitations

- PDF generation and rendering depend on tools available in the active GitHub Copilot environment. A successful run on one laptop does not guarantee identical behavior elsewhere.
- Financial and visual validation are different checks. A structurally valid PDF is not proof that its layout was visually inspected.
- Synthetic supplier details, VAT identifiers and payment information are test fixtures, not verified real registrations or payment destinations.
- The default 21% VAT is a synthetic scenario convention, not a rule for every transaction.
- Credit-note accounting behavior is not yet fully designed or acceptance-tested.
- Invoice-number uniqueness is checked within a batch, not across all users or sessions.

## Release readiness

The project owner reports that the modular agent loads and generates invoices correctly and that the previously identified defects were retested successfully. This supports preparing **v1.0.0** as the first GitHub Release. Release publication should use a commit containing the latest agent, both skills, README and this testing document.
