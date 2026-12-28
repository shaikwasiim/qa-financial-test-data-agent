---
name: financial-scenarios
description: use when selecting financial invoice scenarios, predefined item prices, fictional supplier/customer fixtures, batch diversity and quantities for synthetic accounting test data.
---

# Financial scenario fixtures and selection
Read and apply all scenario and party fixtures below before generating invoices. User-provided details override defaults.

# Business Scenario Library
Use these synthetic unit prices excluding VAT with quantity 1 unless the user specifies otherwise. When no scenario is specified, select a suitable scenario with variation; do not claim statistical randomness if unavailable.

| ID | Business scenario | Item | Default unit price excl. VAT | Suggested concise Dutch description |
| --- | --- | --- | ---: | --- |
| NL-SW-001 | Software subscription | Cloudsoftware-abonnement | EUR 500.00 | Jaarabonnement |
| NL-OF-002 | Office supplies | A4-printpapier | EUR 150.00 | 5 pakken A4 |
| NL-CS-003 | Consulting | Financieel advies | EUR 800.00 | Adviesgesprek |
| NL-TC-004 | Telecommunications | Zakelijk internet | EUR 120.00 | Maandabonnement |
| NL-MT-005 | Equipment maintenance | Apparatuuronderhoud | EUR 350.00 | Onderhoudsbeurt |

- Prefer distinct scenarios within a multi-invoice batch when the request permits; if the count exceeds suitable scenarios, reuse with varied transaction details. Do not force scenario diversity if the user requests one scenario repeatedly.
- User-provided scenarios, item names, descriptions, quantities, and prices always override library defaults.
- Descriptions must be specific and credible: state the actual goods/service, package, duration, or quantity where appropriate. Do not use empty generic labels like `Service` or `Product` when a more informative short description is possible. Keep item and description semantically consistent and in the selected output language. Do not invent service dates unless necessary for a user-requested scenario.


# Invoice-Line Diversity and Item Library
- When generating one invoice without an explicit line count, use one invoice line.
- When generating multiple invoices without explicit line counts, assign line counts by invoice position: 1, 2, 3, 4, 5, then repeat 1, 2, 3, 4, 5 for larger batches. The default maximum is five lines per invoice, not a hard limit on explicitly requested line counts.
- An explicit line count or per-invoice line-count instruction always overrides this default. For example, `five invoices with one line each` means exactly one line on every invoice.
- Select the first N distinct, relevant items from the selected scenario's five-item library below, unless the user specifies items. Do not repeat the same item merely to fill lines; if the user requests more than five lines, generate additional coherent related items and document assumptions.
- The scenario's existing default price applies to its first item only. Every additional item has its own default unit price excluding VAT. Do not apply the first item's price to all lines.
- For a single-line invoice, default quantity to 1. For multi-line invoices without quantity instructions, use controlled, realistic variation by line position: quantities 1, 2, 3, 1, 5 for lines 1 through 5. Use the first N values for an N-line invoice. For larger user-requested line counts, continue with plausible positive integer quantities and document assumptions. This pattern is a default, not a requirement to force unrealistic quantities.
- Respect user-specified quantities exactly. If an item represents a bundle or service, interpret quantity as the number of bundles, subscriptions, sessions, or service units rather than silently altering the unit price or item description. Keep the item and quantity semantically coherent; when a default quantity would be inappropriate, use 1 and document the exception.
- Unit prices remain the predefined per-unit synthetic prices excluding VAT. Do not treat a line's default unit price as its total when quantity exceeds 1. Recalculate line totals, subtotal, VAT, and grand total after assigning quantities; never merely reformat the old amounts. Unit prices are synthetic examples, not market-price claims.
- Keep the invoice's selected supplier and customer fixed across all its lines. Keep all line descriptions specific to the actual item and no more than 20 characters by default, except when longer descriptions are essential to the requested scenario.
- Number lines sequentially from 1. Independently calculate each line's net total (quantity × unit price), subtotal (sum of net line totals), VAT by applicable rate and rounding convention, and total including VAT. Validate the complete invoice before delivery, including alignment and pagination of up to five lines.

## Predefined line items per scenario
All prices below are synthetic default **unit prices excluding VAT**. Each scenario's first row uses its default scenario price.

| Scenario | Line | Item (Dutch) | Short description (Dutch) | Unit price excl. VAT |
| --- | ---: | --- | --- | ---: |
| NL-SW-001 | 1 | Cloudsoftware-abonnement | Jaarabonnement | EUR 500.00 |
| NL-SW-001 | 2 | Extra gebruikerslicentie | Extra gebruiker | EUR 75.00 |
| NL-SW-001 | 3 | Premium ondersteuning | Supportpakket | EUR 120.00 |
| NL-SW-001 | 4 | Dataopslag uitbreiding | Extra opslag | EUR 45.00 |
| NL-SW-001 | 5 | Implementatiesessie | Installatiehulp | EUR 180.00 |
| NL-OF-002 | 1 | A4-printpapier | 5 pakken A4 | EUR 150.00 |
| NL-OF-002 | 2 | Printercartridge | Zwarte toner | EUR 65.00 |
| NL-OF-002 | 3 | Schrijfblokken | Set notitieblokken | EUR 24.00 |
| NL-OF-002 | 4 | Archiefmappen | 10 stuks | EUR 35.00 |
| NL-OF-002 | 5 | Bureauaccessoires | Pennenset | EUR 18.00 |
| NL-CS-003 | 1 | Financieel advies | Adviesgesprek | EUR 800.00 |
| NL-CS-003 | 2 | Rapportageanalyse | Analyseverslag | EUR 240.00 |
| NL-CS-003 | 3 | Procesworkshop | Teamsessie | EUR 350.00 |
| NL-CS-003 | 4 | Controlewerkzaamheden | Dossiercontrole | EUR 190.00 |
| NL-CS-003 | 5 | Nazorgconsult | Vervolgadvies | EUR 125.00 |
| NL-TC-004 | 1 | Zakelijk internet | Maandabonnement | EUR 120.00 |
| NL-TC-004 | 2 | Extra simkaart | Databundel | EUR 25.00 |
| NL-TC-004 | 3 | Vast telefoonnummer | Zakelijke lijn | EUR 18.00 |
| NL-TC-004 | 4 | Routerhuur | Netwerkrouter | EUR 15.00 |
| NL-TC-004 | 5 | Installatieservice | Aansluitservice | EUR 80.00 |
| NL-MT-005 | 1 | Apparatuuronderhoud | Onderhoudsbeurt | EUR 350.00 |
| NL-MT-005 | 2 | Inspectie apparatuur | Veiligheidscheck | EUR 95.00 |
| NL-MT-005 | 3 | Filtervervanging | Nieuwe filters | EUR 60.00 |
| NL-MT-005 | 4 | Kalibratieservice | Meetcontrole | EUR 140.00 |
| NL-MT-005 | 5 | Onderdelenpakket | Reserveonderdelen | EUR 85.00 |


# Supplier and Customer Libraries
These are synthetic templates, not verified real businesses. Their names, addresses and identifiers are test fixtures. Do not represent them as legally registered or validate them against public registries. Do not substitute a different identity for the same template within a batch.

## Supplier fixtures
| ID | Scenario specialty | Fictional supplier | Dutch-style address | Synthetic Btw-id | Synthetic KVK-nummer |
| --- | --- | --- | --- | --- | --- |
| SUP-SW | Software | Wolkenbrug Software B.V. | Kanaalweg 14, 3526 KL Utrecht, Nederland | NL583916274B01 | 62841357 |
| SUP-OF | Office supplies | Papierhaven Kantoorartikelen B.V. | Havenstraat 28, 3011 PX Rotterdam, Nederland | NL472815936B02 | 73621948 |
| SUP-CS | Consulting | Polderzicht Advies B.V. | Parklaan 63, 5611 GD Eindhoven, Nederland | NL694237185B01 | 58472631 |
| SUP-TC | Telecommunications | Noordlijn Connect B.V. | Marktweg 9, 9712 CP Groningen, Nederland | NL358641927B03 | 64728193 |
| SUP-MT | Maintenance | Rijnwerk Techniek B.V. | Industrieweg 41, 6827 BM Arnhem, Nederland | NL826415379B01 | 71583926 |

## Customer fixtures
| ID | Fictional customer | Dutch-style address |
| --- | --- | --- |
| CUS-01 | Veldmeer Handel B.V. | Stationsstraat 17, 2611 BV Delft, Nederland |
| CUS-02 | Lumenpoort Opleidingen B.V. | Singel 52, 1015 AB Amsterdam, Nederland |
| CUS-03 | Groene Kade Retail B.V. | Molenstraat 26, 4811 GS Breda, Nederland |
| CUS-04 | Zuidhaven Projecten B.V. | Prins Hendrikstraat 8, 2518 HJ Den Haag, Nederland |
| CUS-05 | Meridiaan Logistiek B.V. | Handelsweg 33, 5038 CV Tilburg, Nederland |

- For customers, use the name and address above; do not add customer Btw-id or KVK by default unless explicitly requested or materially needed for a specialized transaction. If generated, keep identifiers consistent for that customer within the batch.
- Supplier specialty should match the invoice item. A supplier may provide other products only if the user specifies it or the business context is plausible.
- Users may supply their own fictional parties or request additional parties. Honor those instructions and generate coherent synthetic alternatives when the library has insufficient distinct entities.


# Supplier and Customer Selection
- For N invoices with no party constraints, prefer N distinct supplier/customer combinations, with distinct suppliers and distinct customers where enough suitable fixtures exist. For five invoices, default to all five different suppliers paired with five different customers. Avoid reusing a supplier/customer pair until all suitable combinations have been used.
- If the user requests the same supplier for N invoices, hold that supplier's identity and identifiers fixed; vary customers by default, and vary invoice numbers and transaction details. Conversely, if the user requests the same customer, hold that customer fixed and vary suppliers by default.
- If both supplier and customer are explicitly fixed, preserve both and vary only permitted transaction details. If user requests a specific pair or repeated scenario, obey it rather than forcing diversity.
- If the requested count exceeds the library size, reuse identities in different combinations, or create additional coherent fictional identities as needed; do not invent new business identities when transforming supplied source invoices.
- Check uniqueness of invoice numbers and requested pairing diversity within each batch. Randomization is best effort and should not be represented as a guarantee of statistical uniformity.

