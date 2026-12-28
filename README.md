# Financial Test Data Generator for GitHub Copilot

**Generate realistic, synthetic accounting invoice test data from short prompts.**

Financial Test Data Generator is a GitHub Copilot custom agent for QA engineers who need purchase and sales invoice PDFs without manually entering every field, item, or calculation. It uses **one custom agent and two supporting skills**. Users interact with one agent; the skills provide reusable scenario data and PDF-generation guidance.

**Version:** 1.0.0 candidate for publication. The modular configuration and previously reported defects have been retested successfully by the project owner in VS Code. PDF creation and visual inspection still depend on capabilities available in each user's environment.

## What it does

- Generates synthetic **purchase and sales invoice PDFs** using Netherlands, EUR and 21% VAT-exclusive defaults.
- Supports **Dutch and English** content, field names, payment text and filenames based on the user's request.
- Understands short prompts such as `Generate an invoice` and applies documented defaults.
- Separates **test cases** from **test data**: requests to write test cases are redirected, not converted into unwanted PDFs.
- Uses five predefined business scenarios, **25 items**, five fictional suppliers and five fictional customers.
- Varies invoice lines, quantities and supplier/customer combinations in batches, unless the user specifies otherwise.
- Checks financial calculations and, where tooling permits, the rendered PDF layout.
- Saves completed files under the actual workspace project's `generated-invoices/` folder.

## Architecture

The original single-file agent exceeded the prompt-length limit in GitHub Copilot. The instructions were reorganized without introducing multiple agents or requiring additional software installations.

| Component | File | Responsibility |
|---|---|---|
| **Custom agent** | `.github/agents/test-data-generator.agent.md` | Understands requests, enforces scope, selects language and applies invoice defaults. |
| **Financial Scenarios skill** | `.github/skills/financial-scenarios/SKILL.md` | Provides business scenarios, fictional parties, item prices, line variation and batch-selection rules. |
| **Invoice PDF Generation skill** | `.github/skills/invoice-pdf-generation/SKILL.md` | Guides PDF creation, layout, filenames, output location and financial/visual validation. |

The main agent is approximately **12,762 characters**, below the 30,000-character limit reported by GitHub Copilot during testing. Both skills must be available in the project for the full generation workflow. Splitting the configuration does not guarantee that every Copilot environment has a working PDF renderer.

### Repository structure

```text
project-root/
├── .github/
│   ├── agents/
│   │   └── test-data-generator.agent.md
│   └── skills/
│       ├── financial-scenarios/
│       │   └── SKILL.md
│       └── invoice-pdf-generation/
│           └── SKILL.md
├── README.md
├── .gitignore
└── generated-invoices/          # Created when generation is supported
    ├── Inkoopfactuur_ABCD123456.pdf
    └── SalesInvoice_EFGH654321.pdf
```

The filenames above are examples. Generated PDFs belong in `generated-invoices/`, **not** inside `.github/agents/`, `.github/skills/` or a Copilot chat directory.

## Quick start

1. Open a project folder in **Visual Studio Code** with a compatible GitHub Copilot environment.
2. Copy the entire `.github/agents/` and `.github/skills/` folders into the **root of that project**. Keep both `SKILL.md` files at the paths shown above.
3. Open GitHub Copilot Chat and select **Financial Test Data Generator** from the custom agents list.
4. Try `Generate a Dutch purchase invoice with three invoice lines.`
5. Check the generated PDF in `<project-root>/generated-invoices/` and review the reported validation results.

No separate Python, ReportLab, PyMuPDF or other package installation is required by this project. Actual PDF generation depends on tools already available to the Copilot environment. VS Code may request permission before running commands or writing files.

## Scope and conversation behavior

The agent specializes in **financial test data**, not general test-case design or automation-framework development. It classifies the user's request before using PDF tools or creating files.

| User request | Intended behavior |
|---|---|
| `Generate test cases.` | Explain its specialization and offer relevant financial test data. **No PDF or PDF-tool calls.** |
| `Generate test data for these test cases.` | Use the supplied cases as requirements for financial test data; ask only for critical missing accounting details. |
| `What test data should I use to test VAT calculations?` | Discuss useful scenarios without generating files. |
| `Write a Selenium automation framework.` | Briefly redirect to a more suitable coding assistant. |
| `Generate a purchase invoice.` | Generate an invoice using applicable defaults and validation rules. |

For a bare test-case request, the intended response is:

> I'm configured to generate financial test data rather than test cases. I can create sample invoices and other accounting documents to support your testing. What kind of test data do you need?

Relevant accounting and test-data discussions can continue without a fixed message limit. Earlier exploratory examples do not automatically become confirmed invoice requirements.

## Language selection

Language is chosen **only after** the request has been identified as a document-generation request.

1. Use the **explicit output language**, if requested.
2. Otherwise use the **current prompt language** when it is Dutch or English.
3. Otherwise default to **Dutch** for mixed, other or unclear-language requests.

Netherlands, EUR and 21% VAT defaults do **not** force the output to be Dutch. Proper business names, addresses, identifiers and literal user-provided text are preserved unless translation is requested.

| Request language | Main PDF title | Purchase filename | Sales filename |
|---|---|---|---|
| Dutch | `Factuur` | `Inkoopfactuur_<nummer>.pdf` | `Verkoopfactuur_<nummer>.pdf` |
| English | `Invoice` | `PurchaseInvoice_<number>.pdf` | `SalesInvoice_<number>.pdf` |

A smaller document classification, such as `Inkoopfactuur` or `Purchase Invoice`, appears inside the PDF by default. Users can hide that secondary label without removing the document type from the filename.

## Example prompts

| Prompt | Expected result |
|---|---|
| `Generate an invoice.` | One English purchase invoice using default synthetic data. |
| `Maak een inkoopfactuur.` | One Dutch purchase invoice. |
| `Generate three purchase invoices.` | Three PDFs, with 1, 2 and 3 lines and varied suitable parties. |
| `Generate two sales invoices with one line each.` | Two one-line sales invoices; the explicit count overrides variation. |
| `Maak vijf facturen voor dezelfde klant.` | Keep the same customer and vary suppliers where suitable. |
| `Generate a purchase invoice in Dutch without the classification label.` | Dutch PDF without the secondary label, retaining a type-aware filename. |
| `Generate an invoice with reverse-charge VAT.` | Ask for critical missing tax-treatment details before generating. |
| `Generate test cases.` | Helpful redirection; no PDF. |
| `Generate test data for these test cases.` | Use supplied test cases to generate relevant financial test data. |

## Default invoice specifications

| Setting | Default |
|---|---|
| Document type | Purchase invoice |
| Jurisdiction and currency | Netherlands, EUR |
| VAT | 21% exclusive, as a **synthetic scenario default**, not a universal legal rule |
| Date format | `dd-mm-yyyy` |
| Invoice date | Current local date |
| Due date | Invoice date plus 30 calendar days |
| Invoice number | Four uppercase letters followed by six digits; unique within a batch, not globally guaranteed |
| Parties | Fictional Dutch-style supplier and customer addresses |
| Supplier identifiers | Synthetic Dutch-format Btw-id and eight-digit KVK number |
| Invoice lines | One for a single invoice; batches default to 1, 2, 3, 4, 5 lines, then repeat |
| Quantities | One for single-line invoices; realistic controlled variation for multi-line invoices |
| Prices | Scenario-specific synthetic unit prices excluding VAT |
| Payment information | Test IBAN `NL21BLGW9876543210` and 30-day payment text |
| Footer | Visible AI-generated test-data disclaimer |

User instructions override noncritical defaults. For specialized accounting rules, the agent asks focused questions rather than guessing. Descriptions are normally short, but can be longer when needed for a requested scenario.

### Scenario and party libraries

The **Financial Scenarios** skill contains five scenarios with five related items and their own unit prices each.

| Scenario | Example item | Default unit price excl. VAT |
|---|---|---:|
| Software subscriptions | Cloudsoftware-abonnement | EUR 500.00 |
| Office supplies | A4-printpapier | EUR 150.00 |
| Consulting | Financieel advies | EUR 800.00 |
| Telecommunications | Zakelijk internet | EUR 120.00 |
| Equipment maintenance | Apparatuuronderhoud | EUR 350.00 |

It also contains five fictional supplier fixtures and five fictional customer fixtures. In a batch, the agent favors distinct combinations and appropriate scenario items. Explicitly requested parties, quantities, items and prices take priority.

### Currency formatting

- Dutch EUR output: **€ 1.390,00**.
- English EUR output: **€1,390.00**.
- If the PDF renderer cannot display `€` reliably, the agent should use a readable `EUR` prefix consistently and report that fallback, not display `?` as if validated.

## Output location and filenames

The intended output folder is:

```text
<actual-project-root>/generated-invoices/
```

The agent should identify the VS Code workspace containing its `.github/agents/` configuration. It must not silently treat `.copilot/chats/` or another session directory as the final project root.

- An explicit accessible output path overrides the default.
- If multiple project roots are plausible, the agent should ask which one to use.
- One separate PDF per invoice is the default; a combined PDF is created only when requested.
- Files must not be silently overwritten. Invoice numbers in filenames must match the PDF.
- The agent should verify final paths and report access failures honestly.
- GitHub Copilot and VS Code filesystem permissions still apply.

Add this to `.gitignore` to keep generated test PDFs out of new commits:

```gitignore
generated-invoices/
```

This does not automatically remove PDFs already committed to Git.

## Validation and quality safeguards

The **Invoice PDF Generation** skill defines separate validation outcomes:

| Validation | Checks | Possible status |
|---|---|---|
| **Financial** | Quantities × unit prices, line totals, subtotals, VAT, rounding, grand totals and batch consistency | PASS / FAIL / NOT CHECKED |
| **Visual** | Rendered euro glyphs, overlaps, clipping, wrapped descriptions, columns, totals, page breaks and footer | PASS / FAIL / NOT CHECKED |

A structurally readable PDF is **not** proof of a visual pass. When a check fails, the agent may correct and regenerate up to **two times** after the initial attempt. If inspection is unavailable, the relevant status must be **NOT CHECKED**, not PASS.

## Testing and quality history

Testing in GitHub Copilot with VS Code identified several issues, which informed the current instructions:

| Finding | Improvement |
|---|---|
| Euro sign appeared as `?` | Font/encoding checks and documented `EUR` fallback |
| Multi-line invoice rows and totals overlapped | Dynamic row heights and totals positioned after the last line |
| PDFs appeared under Copilot chat folders | Explicit workspace-root output and final-path verification |
| `Generate test cases` created an unwanted invoice | Intent classification before tool execution |
| English prompt generated a Dutch filename | Explicit language-selection precedence |
| Agent prompt exceeded 30,000 characters | One compact agent plus two supporting skills |

The project owner reports successful retesting of the modular architecture and the earlier defects. These are user-reported acceptance results; this README is not an automated test report. A separate `docs/TESTING.md` can hold reproducible prompts and execution evidence.

### Suggested acceptance tests

1. `Generate test cases.`: redirect; no files or PDF-tool calls.
2. `What test data should I use to test VAT calculations?`: discuss without files.
3. `Generate test data for these test cases.` with supplied cases: generate relevant data.
4. `Generate an invoice.`: English PDF and filename using defaults.
5. `Maak een verkoopfactuur.`: Dutch labels and sales filename.
6. `Generate three purchase invoices.`: three separate PDFs with 1/2/3 lines, varied parties and correct calculations.
7. `Generate a Dutch purchase invoice with three invoice lines.`: no overlap and correct `€` or reported `EUR` fallback.
8. Confirm the PDFs are in the project-root `generated-invoices/` folder.
9. Confirm financial and visual validation statuses accurately reflect performed checks.
10. Confirm both skills are discovered and the agent loads without the prompt-length error.

## Limitations

- **Environment-dependent PDF creation:** An agent instruction file is not a PDF renderer. If available tools cannot create or inspect PDFs, the agent should provide a structured draft and report what was not done. It must not require extra installations.
- **Synthetic data:** Names, addresses, Btw-ids and KVK numbers are fictional fixtures, not verified registrations. The fixed IBAN is not a verified payment destination; a separate requested mode can create a checksum-valid synthetic IBAN without proving account existence.
- **VAT rules:** The 21% VAT default is for test data. Specialized or international transactions may require clarification and authoritative accounting guidance.
- **Credit notes:** Filename patterns are proposed, but credit-note signs, original-invoice references and accounting validation have not yet been fully designed or acceptance-tested.
- **Number uniqueness:** Batch uniqueness is checked; uniqueness across independent sessions is not guaranteed.
- **Not for real billing:** Generated invoices are synthetic QA artifacts, not documents for actual payments, tax filings or customer billing.

## Roadmap

- Maintain reproducible acceptance-test evidence in `docs/TESTING.md`.
- Improve repeatability using saved invoice specifications and scenario IDs.
- Design and test credit-note functionality separately before advertising it as supported.
- Consider a standardized PDF renderer only if environment differences require one; keep the no-mandatory-installation approach where practical.

## License and contributions

No license is included by default. Add a suitable license if you want to grant others explicit reuse rights. Issues and pull requests should include a reproducible prompt, environment details, expected and actual results, and synthetic examples.

**Use synthetic QA data only.** Do not upload confidential employer information, credentials or sensitive personal financial records.
