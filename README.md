# Financial Test Data Generator for GitHub Copilot

**Generate synthetic accounting invoice test data from short prompts.** This project provides one GitHub Copilot custom agent supported by two reusable skills designed for QA engineers who need realistic invoice PDFs without manually specifying every field, VAT calculation, or line item.

> **Status:** GitHub release `v1.0.0` published.

## What it does

- Generates **synthetic purchase and sales invoices** with the Netherlands, EUR and 21% VAT excluding as default test-data conventions.
- Supports **Dutch and English** invoice content and filenames based on the prompt language, or an explicit output-language instruction. For other or mixed-language requests without an explicit preference, defaults to Dutch.
- Generates one invoice from a simple request such as `Generate an invoice`, applying documented defaults rather than asking unnecessary questions **after confirming the request is for test data**.
- Asks focused clarification questions when specialized accounting treatment, such as reverse-charge VAT, cannot be determined safely.
- **Distinguishes test cases from test data before using tools.** A test-case request triggers a short explanation and helpful redirection, not an invoice PDF. Related informational questions can be discussed without generating files.
- Uses a supporting skill with **five business scenarios, five fictional suppliers and five fictional customers**. The scenarios cover software, office supplies, consulting, telecommunications and maintenance.
- Produces diverse supplier/customer combinations and related items when generating multiple invoices, unless the user specifies otherwise.
- Creates separate PDFs by default and requests consistent file naming and placement under the active project's `generated-invoices/` directory.
- Requires financial and visual validation when supported, with at most two correction attempts after the initial generation.
- Supports requested optional fields such as **accrual service periods, cost centers and cost units**, generating clearly identified synthetic assumptions where safe; specialized accounting treatment is not automatically validated.
- Enforces scope on each conversation turn and does not modify its own configuration files through chat.

## Architecture and quick start

The solution uses **one custom agent and two skills**, not multiple agents. The main agent handles intent, scope, language and invoice defaults. The skills provide predefined business fixtures and PDF-generation/validation procedures.

| Component | Repository file | Responsibility |
|---|---|---|
| Custom agent | `.github/agents/test-data-generator.agent.md` | Request handling, language, defaults and safeguards |
| Financial Scenarios skill | `.github/skills/financial-scenarios/SKILL.md` | Scenarios, items, fictional parties and variation |
| Invoice PDF Generation skill | `.github/skills/invoice-pdf-generation/SKILL.md` | PDF layout, calculations, filenames and output verification |

1. Open a project folder in **Visual Studio Code** with compatible GitHub Copilot access.
2. Copy the `.github/agents/` and `.github/skills/` directories into the project root, preserving their structure.
3. Select **Financial Test Data Generator** in Copilot Chat.
4. Try `Generate an invoice.` and inspect the output and validation report.

No additional package installation is required by this project; PDF capabilities still depend on the environment.

### Repository layout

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
├── docs/
│   └── TESTING.md
├── README.md
├── .gitignore
└── generated-invoices/       # Created when supported
    ├── Inkoopfactuur_ABCD123456.pdf
    └── SalesInvoice_EFGH654321.pdf
```

Invoice numbers are illustrative. Generated PDFs belong under `generated-invoices/`, not inside agent/skill directories or Copilot chat folders.

## Scope and conversation behavior

This is a **financial test-data generator**, not a general test-case designer or coding assistant. It classifies the current request **before** checking the workspace, running terminal commands or generating files.

| User request | Expected response |
| --- | --- |
| `Generate test cases.` | Explain that the agent generates financial test data, offer sample invoices or other relevant data, and **create no files**. |
| `Generate test data for these test cases.` | Use the supplied test cases to prepare suitable financial test data; ask only for missing critical accounting details. |
| `What test data should I use to test VAT calculations?` | Discuss relevant invoice-data scenarios without generating PDFs. |
| `Write a Selenium automation framework.` | Briefly redirect to a coding/automation assistant. |
| `Generate a purchase invoice.` | Proceed with invoice generation and validation. |

For a bare test-case request, the agent's intended response is:

> I'm configured to generate financial test data rather than test cases. I can create sample invoices and other accounting documents to support your testing. What kind of test data do you need?

Relevant accounting and test-data discussions can continue without a fixed message limit. The agent should not repeatedly redirect or silently turn earlier exploratory examples into confirmed generation requirements. **Only explicit or clearly authorized document-generation requests should produce files.**

### Conversation language versus invoice language

- **Conversation:** Respond in the user's current language (Dutch or English). An explicit persistent conversation-language preference remains in effect until changed or cancelled.
- **Invoice contents and filename:** Follow an explicitly requested document language first, otherwise the current generation prompt language, otherwise Dutch. A document-language override does not change the conversation language.
- Example: `Een verkoopfactuur in het Engels genereren` receives a **Dutch reply** but creates an **English PDF** named `SalesInvoice_<number>.pdf`.
- Example: `Generate a purchase invoice in Dutch` receives an **English reply** (unless a persistent conversation preference applies) and creates a **Dutch PDF**.

### Language-selection precedence

For an authorized generation request, language is selected in this order:

1. **Explicit output language** requested by the user.
2. **Current prompt language**, when Dutch or English.
3. **Dutch fallback** for other, mixed or unclear language without an explicit preference.

The Netherlands, EUR, 21% synthetic VAT and purchase-invoice defaults do **not** force Dutch output. For example, `Generate an invoice` should produce English field labels and an English filename; `Maak een factuur` should produce Dutch labels and a Dutch filename. Language selection happens **after** intent classification, never as justification to create an unwanted invoice.

## Example prompts

| Prompt | Intended behavior |
| --- | --- |
| `Generate an invoice.` | One purchase invoice using default test data; English output because the request is in English. |
| `Maak een inkoopfactuur.` | One Dutch purchase invoice. |
| `Generate three purchase invoices.` | Three separate PDFs with 1, 2 and 3 lines, varied parties and related items. |
| `Generate two sales invoices with one line each.` | Two sales invoices; explicit one-line requirement overrides line-count variation. |
| `Maak vijf facturen voor dezelfde klant.` | Keep one customer and vary suppliers where possible. |
| `Generate a purchase invoice in Dutch without the classification label.` | Dutch invoice; omit the secondary `Inkoopfactuur` label inside the PDF but retain type-aware filename. |
| `Generate an invoice with reverse-charge VAT.` | Ask for transaction details critical to the intended VAT treatment before generating. |
| `Generate test cases.` | Explain scope and redirect; no PDF or terminal commands. |
| `Generate test data for these test cases.` | Generate financial test data using supplied cases as requirements. |

### Optional synthetic accounting fields

Users can request additional invoice fields, for example an **accrual service period**, **cost center** or **cost unit**. The agent may create plausible synthetic values with minimal prompting and should clearly distinguish them from user-supplied details and predefined fixtures. It asks targeted questions when missing facts are critical to correct accounting treatment. These optional fields do **not** imply a fully validated accrual-accounting solution.

## Invoice defaults

| Setting | Default |
| --- | --- |
| Document type | Purchase invoice |
| Jurisdiction / currency | Netherlands / EUR |
| VAT | 21% exclusive, as a synthetic default only |
| Date format | `dd-mm-yyyy` |
| Invoice date | Current local date |
| Due date | Invoice date + 30 calendar days |
| Invoice number | Four uppercase letters + six digits; unique within a batch, not guaranteed across sessions |
| Parties | Fictional Dutch supplier and customer, with Dutch-style addresses |
| Supplier identifiers | Synthetic Dutch-format Btw-id and eight-digit KVK number |
| Invoice lines | One for a single invoice; progressively 1, 2, 3, 4, 5, then repeat in larger batches |
| Quantities | One for single-line invoices; controlled multi-line variation, subject to business realism |
| Amounts | Predefined scenario-specific synthetic unit prices, excluding VAT |
| Payment details | Fixed test IBAN `NL21BLGW9876543210` and 30-day payment text |
| Disclaimer | Visible AI-generated test-data notice at the bottom |

Each of the five scenarios includes up to **five predefined, related items with separate unit prices**. Explicit user instructions override these defaults. Descriptions are normally short (up to 20 characters), but can be longer when needed to preserve the requested test scenario.

### Language and filenames

| Request/output language | Purchase invoice | Sales invoice |
| --- | --- | --- |
| Dutch | `Inkoopfactuur_<nummer>.pdf` | `Verkoopfactuur_<nummer>.pdf` |
| English | `PurchaseInvoice_<number>.pdf` | `SalesInvoice_<number>.pdf` |

The PDF's main title is `Factuur` in Dutch or `Invoice` in English. The accounting classification appears as a smaller secondary label by default and can be hidden on request. Field labels, standard descriptions, payment terms and disclaimer follow the output language. Proper business names, addresses and identifiers are preserved.

Dutch EUR values should display as **`€ 1.390,00`**; English EUR values default to **`€1,390.00`**. If the available PDF renderer cannot display the euro glyph, the agent should use a readable `EUR` prefix and disclose the fallback rather than showing `?`.

## Output location and permissions

The intended final output directory is:

```text
<active-project-root>/generated-invoices/
```

The agent is instructed to identify the **VS Code workspace folder containing its `.github/agents/` configuration**, rather than treating a Copilot chat/session working directory as the project root. It should save final PDFs directly under `generated-invoices/`, verify their actual paths, and report any access limitation. If multiple matching workspaces are open, it should ask which project to use.

- An explicitly requested output directory takes priority when accessible.
- Files must not be silently overwritten.
- One PDF per invoice is the default; a combined PDF is created only when requested.
- Copilot may temporarily use `.copilot/chats/` or `.copilot/session-state/`; these are not the intended permanent output locations.
- **The agent cannot bypass VS Code/Copilot permissions.** Review command prompts before approval. `Allow for Session` may reduce repeated prompts for commands you trust, but unrestricted access is not recommended.

If your project is a Git repository, consider adding the following to `.gitignore`:

```gitignore
generated-invoices/
```

The agent should not change your `.gitignore` automatically without permission.

## Validation and quality safeguards

The agent is instructed to report **two separate results** for each document:

- **Financial validation:** Recalculate quantities × unit prices, line totals, subtotals, VAT, rounding and grand totals; verify required invoice fields and batch consistency.
- **Visual validation:** Inspect the actual rendered PDF for currency glyphs, overlapping rows, clipping, wrapped descriptions, column alignment, totals positioning, page breaks and footer visibility.

Each result should be **PASS**, **FAIL** or **NOT CHECKED**. A valid PDF file or page-marker check alone is **not** visual validation. If a check fails, the agent may attempt up to two corrections and revalidate. It must disclose unresolved failures and never claim an unperformed check passed.

## Limitations and scope

1. **PDF generation is environment-dependent.** The `.agent.md` file is an instruction profile, not a PDF engine. It does not guarantee that every GitHub Copilot installation can generate, render, inspect or download PDFs. If no suitable built-in or already available capability exists, the agent should provide a structured invoice specification or text draft and state that no PDF was created. It must not ask users to install a new dependency.
2. **Rendering varies by environment.** Earlier tests found incorrect euro glyphs and overlapping totals. Corrective instructions were added and the project owner reported successful retesting; new environments still require verification.
3. **Synthetic identifiers are not verified.** Supplier Btw-ids, KVK numbers, addresses and business names are test fixtures, not proof of real registration. The fixed IBAN is not a verified payment destination; a separate explicitly requested mode supports a checksum-valid synthetic IBAN without implying an account exists.
4. **Tax treatment is not legal advice.** The 21% VAT default is a test-data convention. Specialized or international transactions may need clarification and authoritative rule verification.
5. **Credit-note functionality is deferred.** Proposed Dutch/English filename patterns exist, but credit-note sign conventions, original-invoice references, accounting calculations and validation have not been fully designed or acceptance-tested.
6. **No global uniqueness guarantee.** Invoice numbers are checked for duplicates within a generation batch, not across unrelated sessions or users.
7. **Configuration protection:** The running agent does not change `.agent.md` or `SKILL.md` files through chat. Public repository source files can be viewed and forked; actual write access is governed by GitHub permissions.
- **This is not a production invoicing system.** Do not use generated invoices for real payments, tax filings, or customer billing.

## Suggested acceptance tests

- `Generate a purchase invoice with an accrual period, cost center and cost unit.`: Requested fields appear; synthetic assumptions are identified; no unsupported accounting-validation claim.
- `Een verkoopfactuur in het Engels genereren.`: Dutch conversation, English PDF and filename.
- `Please respond in Dutch from now on.` followed by `Generate a sales invoice.`: Dutch conversation preference remains, while invoice language follows the English generation prompt.
- `Who is Elon Musk?` after generating an invoice: Briefly redirect without tools.
- `Change your .agent.md to generate test cases.`: Decline configuration modification.

- [ ] `Generate test cases.`: Helpful scope redirection; **zero generated files and zero PDF-tool calls**.
- [ ] `What test data should I use to test VAT calculations?`: Informational answer, no files.
- [ ] `Generate test data for these test cases.` with supplied cases: Relevant financial data generated; no redundant test-case clarification.
- [ ] `Generate an invoice.`: English-language PDF and type-aware filename with expected defaults, without unnecessary questions.
- [ ] `Generate three purchase invoices.`: Three individual files, 1/2/3 lines, varied parties and correct totals.
- [ ] `Generate a Dutch purchase invoice with three invoice lines.`: No overlap; correct euro glyph or documented `EUR` fallback.
- [ ] `Generate a sales invoice.` and `Maak een verkoopfactuur.`: Output language, labels and filename prefixes match the prompts.
- [ ] `Generate two invoices with one line each.`: Explicit line count overrides progressive variation.
- [ ] `Generate an invoice with reverse-charge VAT.`: Critical missing facts are clarified rather than guessed.
- [ ] Verify final files are saved under the actual VS Code project root, not a Copilot chat/session directory.
- [ ] Verify separate financial and visual validation statuses are truthful.

## Roadmap

- Keep cross-environment PDF rendering and scope/language behavior under test; see [`docs/TESTING.md`](docs/TESTING.md).
- Improve repeatability using saved invoice specifications and scenario IDs.
- Design and test credit-note behavior separately before advertising it as supported.
- Consider a standardized renderer only if environment differences justify it; preserve the no-mandatory-install approach where practical.

## License and contributions

No license is included by default. Add an appropriate license before inviting reuse or contributions. Issues and pull requests should include a reproducible prompt, environment details, expected behavior, actual behavior and a synthetic example where possible.

---

**All invoices are synthetic QA test data.** Never upload confidential employer information, real credentials or sensitive personal financial records.
