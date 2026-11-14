# Catalogue reconciliation — 14 November 2026

Source: Craig’s pasted eBay Seller Hub active-listing text supplied with this request. Matched by exact eBay item ID, not title similarity. The snapshot contains 39 offers. Public eBay retrieval returned an error page for the new switch; these commercial facts are owner-supplied Seller Hub evidence, not an independently retrieved live snapshot.

## Result

- Added Allen-Bradley 1783-BMS10CL at A$249, quantity 1, item `198793096439`.

- Reconciled all 31 available catalogue offers against the export: 13 existing prices changed; the other 17 existing prices already matched. The new offer also matches.

- Corrected 1734-PDN available quantity from 4 to 1. All other visible available quantities match the export.

- Retained the two sold product records and their last asking prices.

## Existing price changes

All amounts are AUD per sale unit. Homepage cards, visible product offers, price-bearing metadata and structured data were updated together.

| Product | Previous | Current | eBay item |
|---|---:|---:|---|
| allen-bradley-1734-ib4 | A$25.00 | A$35.00 | [198763694350](https://www.ebay.com.au/itm/198763694350) |
| allen-bradley-1783-bms20cl | A$390.00 | A$359.00 | [198714140303](https://www.ebay.com.au/itm/198714140303) |
| domel-497-3-230 | A$349.00 | A$319.00 | [198721243497](https://www.ebay.com.au/itm/198721243497) |
| mag-view-mvm-050-q | A$400.00 | A$300.00 | [198645719640](https://www.ebay.com.au/itm/198645719640) |
| omega-px2300-0-5bdi | A$425.00 | A$325.00 | [198645489207](https://www.ebay.com.au/itm/198645489207) |
| parker-pps1-1c1-rwl | A$129.00 | A$75.00 | [198702628622](https://www.ebay.com.au/itm/198702628622) |
| perma-pure-fc125-240-5mp | A$550.00 | A$499.00 | [198644525062](https://www.ebay.com.au/itm/198644525062) |
| sensortechnics-ctu7001gy7c2 | A$139.95 | A$99.00 | [198645692654](https://www.ebay.com.au/itm/198645692654) |
| spirax-sarco-fa-150-71497 | A$325.00 | A$275.00 | [198646864549](https://www.ebay.com.au/itm/198646864549) |
| swagelok-6lv-cw4bw4 | A$229.00 | A$190.00 | [198641044435](https://www.ebay.com.au/itm/198641044435) |
| swagelok-kpr1drf412a20000 | A$399.00 | A$349.00 | [198721206357](https://www.ebay.com.au/itm/198721206357) |
| swagelok-pgi-63s-pg300-la01 | A$129.00 | A$99.00 | [198644415676](https://www.ebay.com.au/itm/198644415676) |
| swagelok-ss-dltw4 | A$349.00 | A$290.00 | [198644297312](https://www.ebay.com.au/itm/198644297312) |

## Missing LabTech and automation pages

**LabTech:** every LabTech listing in the supplied export now has a catalogue page.

**Automation:** after adding the 1783-BMS10CL, every Allen-Bradley offer in the supplied export has a page. A separate missing page was found in Ops:

| Item | eBay item | Evidence / next step |
|---|---|---|
| Allen-Bradley 1794-AENT/B Series B, factory-labelled FW 4.3 group | [198768090709](https://www.ebay.com.au/itm/198768090709) | Ops records six 2017 units as owner-reported listed on 3 November. Absent from this export; current price, quantity and listing status remain unconfirmed. Runtime firmware/update history and completed test/reset records also need reconciliation. This group needs its own permanent page; do not reuse the sold factory-FW-4.004 page. |

Ops source: [FW 4.3 group audit](../bs-ops/lots/grays-3037070-lot-5038/items/5038-3037070-1794-aent-fw43/audit.md). This is an Ops-reported listing gap, not confirmation that the offer is still active today.

## Other offers without pages

These eight offers remain outside the existing LabTech/automation catalogue scope. Earlier work explicitly treated AAEON as IT; it is an industrial-computing candidate if that scope is expanded. No new pages were requested for these offers.

| Listing | Asking price | Quantity | eBay item |
|---|---:|---:|---|
| AAEON BOXER-6614-C5-CS-W002 Fanless PC J1900 8GB 128GB Win 10 Pro | A$129.00 | 3 | [198655071471](https://www.ebay.com.au/itm/198655071471) |
| Dell OptiPlex 7040 SFF Desktop PC i5-6500 16GB 256GB NVMe Windows 10 Pro | A$179.00 | 1 | [198705545513](https://www.ebay.com.au/itm/198705545513) |
| Overland SnapServer DX2 12-Bay 2U NAS Xeon E3-1220 v2 16GB 1TB Dual PSU | A$379.00 | 1 | [198716233461](https://www.ebay.com.au/itm/198716233461) |
| Dell OptiPlex 7450 AIO 23.8" i5-6500 8GB 256GB SSD Windows 11 Home | A$139.00 | 1 | [198670092550](https://www.ebay.com.au/itm/198670092550) |
| Superred CHA4012CB-MA-O(RE) 40mm 12V 0.14A 4-Wire Cooling Fan Tested | A$12.95 | 9 | [198793066062](https://www.ebay.com.au/itm/198793066062) |
| Delta DPS-200PB-127 R 200W AC/DC Power Supply PSU 100-240V | A$29.95 | 2 | [198793042815](https://www.ebay.com.au/itm/198793042815) |
| Overland SnapServer 410 1U Fixed Rack Mount Brackets Ears Left Right Pair | A$19.95 | 3 | [198793015053](https://www.ebay.com.au/itm/198793015053) |
| Overland SnapServer 410 HDD Drive Caddy Tray Dark Grey Empty Carrier | A$14.95 | 8 | [198792981363](https://www.ebay.com.au/itm/198792981363) |

## Product evidence and source gaps

The new switch is grounded in the [Stratix Ops audit](../bs-ops/lots/grays-3037070-lot-5025/items/5025-3037070-stratix-5700-batch/audit.md) and [10-port listing record](../bs-ops/lots/grays-3037070-lot-5025/items/5025-3037070-stratix-5700-batch/listing-bms10cl.md), including their owner working updates dated 14 November. The audit references exact-model Rockwell documentation for the port configuration, input, mounting, dimensions and approximate weight. The two refreshed actual-item photos were copied unchanged to `raw-images/` and converted to full-resolution/480 px WebP. The public reference uses audit `5025-3037070`; the proposed ERPNext SKU is not presented as confirmed.

Ops does not yet record this switch’s functional results or final reset/access state. The new page describes identity and visible physical condition only. It does not inherit the 20-port unit’s test results. Seller Hub’s A$249 ask supersedes the unconfirmed A$295 proposal for this site offer. No Ops or ERP records were edited.

The legacy price-only edits add no technical or condition claims. Eight of those items have no matching per-item audit in the current local BenchSpec Ops checkout: SensorTechnics CTU7001GY7C2, Swagelok SS-DLTW4, Swagelok PGI-63S-PG300-LA01, MAG-VIEW MVM-050-Q, OMEGA PX2300-0.5BDI, Swagelok 6LV-CW4BW4, Spirax Sarco FA-150 and Perma Pure FC125-240-5MP. Existing WORK.md records their historical consolidated Lot 31 audit provenance. Their durable per-item records should be located/migrated before materially revising technical copy; this pass only updates owner-supplied public prices.

A specific existing source conflict is flagged for Parker PPS1-1C1-RWL: the site publishes 1/4 in NPT, SPDT/rising-pressure operation, 18-inch leads and stronger physical-condition language, while the current [Ops audit](../bs-ops/lots/grays-5063167-lot-0031/items/13019-parker-pps1-1c1-rwl/audit.md) leaves connection/contact details and out-of-bag condition unverified. Its price is now A$75. Those pre-existing technical claims were not expanded in this price reconciliation.

## Verification

Automated site/publication checks and the item-ID price/quantity/card comparison pass. HTML Validate 11 passes with its `long-title` rule disabled; default validation also flags five pre-existing long titles on unchanged pages. The new switch and updated PDN titles meet that rule. Sitemap XML and diff whitespace checks pass. The sitemap contains 34 URLs: homepage, 31 available records and two sold records. Source originals and WebP dimensions were checked, and the photographs were visually inspected. Desktop/mobile browser rendering is unavailable in this session because the computer-use service reports no available browser; no rendered-layout sign-off is claimed. At the end of the content review these changes were local. Craig subsequently authorised production deployment; see WORK.md and the corresponding GitHub Cloudflare Workers Builds check for publication status.
