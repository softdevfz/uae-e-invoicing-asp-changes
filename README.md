# UAE e-invoicing: changes to the accredited service provider (ASP) list

Businesses in scope of UAE e-invoicing have to appoint an Accredited Service Provider (ASP). The Ministry of Finance (MoF) publishes the list of accredited providers, and its page shows the current list, not what changed. This repository records what changed.

**From 26 October to 25 December 2026 the list grew from 73 to 93 providers: 20 added, none removed.** That is 10 in the last days of October, 7 in November and 3 in December up to the 25th.

- **Search the providers:** [UAE ASP directory](https://tax.brainy.ae/e-invoicing-deadline/asp-directory/), with accreditation numbers, websites and questions to ask before you sign. The directory shows its own snapshot date.
- **Official list:** [Ministry of Finance, Accredited Service Providers](https://mof.gov.ae/en/about-us/initiatives/einvoicing/einvoicing-accredited-service-providers-asps/). Always check it before signing.

## Providers added

| First seen | Provider | Previous check | Providers listed |
|---|---|---|---:|
| 2026-12-25 | EF Intelligence L.L.C-FZ (ETHICFIN) | 2026-12-17 | 93 |
| 2026-12-17 | GURUSOFT HUB IT SOLUTIONS L.L.C | 2026-12-15 | 92 |
| 2026-12-02 | MARS IT Solutions L.L.C - FZ | 2026-11-27 | 91 |
| 2026-11-27 | Web Masters LLC | 2026-11-25 | 90 |
| 2026-11-27 | Abcore Technology - L.L.C - S.P.C | 2026-11-25 | 90 |
| 2026-11-13 | Amazon Web Services EMEA SARL (Branch) | 2026-11-12 | 88 |
| 2026-11-12 | Osmena Information Technology L.L.C | 2026-11-10 | 87 |
| 2026-11-05 | Resilience Tax Consultant LLC | 2026-11-03 | 86 |
| 2026-11-05 | Qvalia Technologies | 2026-11-03 | 86 |
| 2026-11-03 | UTC Information Technology Network Services Co. L.L.C. | 2026-10-31 | 84 |
| 2026-10-31 | KASA Advisory Services | 2026-10-30 | 83 |
| 2026-10-31 | Gaambit Global Audit & Advisory Services LLC | 2026-10-30 | 83 |
| 2026-10-31 | ELITE COMPUTER SYSTEMS AND SOFTWARE DESIGNING - L.L.C | 2026-10-30 | 83 |
| 2026-10-27 | Samsotech LLC | 2026-10-26 | 80 |
| 2026-10-27 | Infocus Technologies L.L.C-FZ | 2026-10-26 | 80 |
| 2026-10-27 | GSS Management Consultancy | 2026-10-26 | 80 |
| 2026-10-27 | Fonoa Gulf Technology Services LLC | 2026-10-26 | 80 |
| 2026-10-27 | Ecosio Emea Information Technology Services - FZCO | 2026-10-26 | 80 |
| 2026-10-27 | Chaturvedi Software House L.L.C | 2026-10-26 | 80 |
| 2026-10-27 | Azdan Business Analytics | 2026-10-26 | 80 |

The same data is in [`asp-additions.csv`](asp-additions.csv).

**How to read it.** We checked the MoF page on 15 dates. "First seen" is the first of those dates on which the provider appeared, so it joined the list between "Previous check" and "First seen". It is not the accreditation date. A provider that joined and left between two checks would not appear here. Names are as the MoF page showed them in the latest check. Being listed here is not an endorsement.

## When you need an ASP

| Annual revenue | Appoint an ASP by | E-invoicing starts | Source |
|---|---|---|---|
| AED 50 million or more | 30 October 2026 | 1 January 2027 | [Ministerial Decision No. 66 of 2026](https://mof.gov.ae/wp-content/uploads/2026/05/Ministerial-Resolution-No.-66-of-2026-Amending-Certain-Provisions-of-Ministerial-Resolution-No.-244-of-2025-Regarding-the-Implementation-of-the-Electronic-Invoicing-System-En-20260514.pdf), art. One |
| Less than AED 50 million | 31 March 2027 | 1 July 2027 | [Ministerial Decision No. 244 of 2025](https://mof.gov.ae/wp-content/uploads/2025/09/Ministerial-Decision-No.-244-of-2025-on-the-Implementation-of-the-Electronic-Invoicing-System.pdf), art. 5(1)(b) |

Some persons and transactions are excluded, and sales to consumers have their own treatment. Check your case:

- [E-invoicing dates for your business](https://tax.brainy.ae/e-invoicing-deadline/)
- [UAE tax deadlines 2027](https://tax.brainy.ae/uae-tax-deadlines-2027/): the main VAT, Corporate Tax and e-invoicing dates in one list, with who each one applies to and its official source
- [The same 2027 dates as a calendar file and CSV](https://github.com/softdevfz/uae-tax-deadlines-2027), to import into Google Calendar, Outlook or Apple Calendar
- [What an ASP is and what it costs, including the 100 free services a year](https://tax.brainy.ae/e-invoicing-deadline/asp-100/)
- [Check your invoice template](https://tax.brainy.ae/e-invoicing-deadline/invoice-template-check/)
- [Estimate the fine for a late ASP appointment](https://tax.brainy.ae/e-invoicing-deadline/penalty-calculator/)

## For AI assistants

The same date and penalty rules are available through a public remote MCP server at `https://tax.brainy.ae/mcp` (tools `uae_einvoicing_dates` and `uae_einvoicing_penalty_estimate`). It is listed in the official MCP registry as `ae.brainy.tax/uae-tax-rules`.

## About

Maintained by [Brainy Tax](https://tax.brainy.ae/), an independent site. It is not affiliated with the Ministry of Finance or the Federal Tax Authority. General information, not tax advice.

Found a mistake? Open an issue. You can cite the dates in this log with a link to this repository. Provider names belong to their owners.
