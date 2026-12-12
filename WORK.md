# Work record — Lot 31 catalogue batch 1

## eBay price reconciliation — 12 December 2026

- Reconciled all 30 available catalogue offers with Craig's current 38-offer Seller Hub Active listings export: 29 exact item IDs plus the sole matching 1734-AENT Series A offer under its current ID `198825402358` (formerly `198750828723`). AENT price remains A$135 and quantity one; both the purchase link and structured Offer now use the supplied current destination. No new physical-unit or testing claim inferred.
- Seven asking prices changed: 1783-BMS20CL A$329 → A$279; 1791DS-IB8XOB8 A$59 → A$45.90; Domel 497.3.230 A$319 → A$259; MAG-VIEW MVM-050-Q A$300 → A$259; Perma Pure FC125-240-5MP A$499 → A$299; SensorTechnics CTU7001GY7C2 A$99 → A$89; Swagelok KPR1DRF412A20000 A$349 → A$299.
- Corrected stale currency mentions in four additional pages whose visible asking prices already matched: OMEGA PX2300-0.5BDI, Parker PPS1-1C1-RWL, Spirax Sarco FA-150 and Swagelok PGI-63S-PG300-LA01. Reconciled all price-bearing metadata/descriptions on the seven changed-price pages as well.
- Reviewed durable Ops audit/listing sources and exact-model item references at local base `e7a7319764845715008b61abe985af717451524c`; the legacy per-item audit gaps and Parker technical-copy conflict remain documented. These edits add only owner-supplied commercial facts; technical/condition/test claims and actual-item photography are unchanged. No Ops, ERPNext or eBay records were edited.
- Twelve detail-page review dates updated and sitemap regenerated. Automated comparison confirms all 30 prices across cards, visible offers, every currency mention, metadata and JSON-LD, all available quantities, and current destinations. Normal/publication catalogue checks pass for 34 HTML pages; sitemap XML and diff checks pass. Normalised before/after comparison proves that product changes are limited to prices/review dates/AENT destination, and all three sold pages remain byte-identical.
- Desktop (1440 px) and mobile (390 px) browser checks pass for all 12 changed detail pages and their catalogue cards: correct prices, current destinations, available status, review dates, decoded images and no horizontal overflow. All 24 rendered price panels were visually reviewed; hierarchy, line wrapping, buttons and prices are clear. Catalogue counts remain 30 available / 3 sold.
- HTML Validate 11.28.0 passes across all 34 pages with the previously documented long-title rule exception; no HTML/layout changes were required.
- Publication continues through the existing GitHub main → Cloudflare Workers Builds pipeline. Final build status and live-host price verification are reported in the task handoff.
- Full comparison: [12 December reconciliation](CATALOGUE_RECONCILIATION_2026-12-12.md). Temporary source/evidence map and review artifacts are ignored under `.qa/price-reconciliation-2026-12-12/`. Eight uncatalogued export offers remain outside this price-only scope.


## eBay price reconciliation and publication — 25 November 2026

- Craig requested price reconciliation, push and deployment. Matched the supplied 39-offer eBay Seller Hub snapshot by exact item ID against all 31 active catalogue offers. Seven prices changed; 24 already matched. The eight offers without catalogue pages remain outside this price-only task.
- Updated catalogue cards, visible offers, price-bearing descriptions/metadata and Product/Offer JSON-LD together:

| Product | Previous AUD | Current AUD | eBay item |
|---|---:|---:|---|
| Allen-Bradley 1734-232ASC FW 4.002 | 54.90 | 45.90 | 198753927515 |
| Allen-Bradley 1734-ADN FW 3.001 | 69.95 | 59.95 | 198748555011 |
| Allen-Bradley 1734-AENT | 149.00 | 135.00 | 198750828723 |
| Allen-Bradley 1783-BMS20CL | 359.00 | 329.00 | 198714140303 |
| Allen-Bradley 1791DS-IB8XOB8 | 99.00 | 59.00 | 198740433703 |
| Swagelok 6LV-CW4BW4 | 190.00 | 149.00 | 198641044435 |
| Swagelok SS-DLTW4 | 290.00 | 249.00 | 198644297312 |

- Reviewed the corresponding Allen-Bradley Ops audit/listing/pricing evidence in `../bs-ops` (`cbeveridge68/benchspec-ops`, base revision `5d0401acbbd997c17675a7c866cbb5cdc34fe73d`). The two Swagelok per-item audit gaps remain as documented in the 14 November reconciliation; Ops `lots/README.md` identifies both exact offers and the earlier site work records their consolidated Lot 31 audit provenance. This update changes only public asking prices and review dates, adding no technical or condition claims. Current owner-supplied selling-channel prices supersede older Ops asking-price snapshots.
- Updated the seven catalogue review dates and regenerated the sitemap. Automated comparison confirms all 31 active prices agree across the supplied snapshot, homepage cards, visible offers and JSON-LD. Changed detail pages differ only in prices and review dates; both sold records remain byte-identical. Normal and publication checks pass across 34 HTML pages; sitemap XML and diff whitespace checks pass.
- Public eBay retrieval failed, so these are owner-supplied Seller Hub prices, not an independently retrieved live snapshot. Desktop/mobile browser review is unavailable: computer-use inventory returned no browsers. Existing layout, assets, identity, technical copy, quantities, availability, eBay destinations and transaction terms are preserved.
- Publication uses the existing GitHub `main` → Cloudflare Workers Builds pipeline for `benchspec-site`, preserving the `site/` web root and domain configuration. Final commit, build result and public-price verification are reported in the task handoff.

## Production publication authorised — 14 November 2026

Craig requested deployment of the reviewed 1783-BMS10CL addition, 13 price corrections and PDN quantity correction. Existing production hosting is Cloudflare Workers Builds for `benchspec-site`, connected to GitHub `main`; the preceding production commit `ba9803cb3980029e005809ea39bfde3df37429c8` has a successful Workers Builds check. Use that existing deployment path, preserving the `site/` web root and current domain configuration. This entry is included in the deployment commit. Its GitHub check and the user-facing handoff record the final build/public-host verification outcome. The earlier local-only statements below describe the completed content-review stage.

Publication preflight: 34 HTML pages pass `tools/check_site.py --publication`; diff whitespace check passes. Visual-browser verification remains unavailable as recorded below. No eBay, ERP, Ops, hosting-access or DNS changes are included.


## Stratix 10-port addition and eBay reconciliation — 14 November 2026

- Added `/products/allen-bradley-1783-bms10cl/`, its available-equipment card and sitemap entry. The catalogue now contains 31 available records and two retained sold records (34 canonical URLs including the homepage).
- Identity, positioning, configuration, condition and selective manufacturer data come from `../bs-ops/lots/grays-3037070-lot-5025/items/5025-3037070-stratix-5700-batch/audit.md` and `listing-bms10cl.md`, including the owner's 14 November working updates. Ops base revision is `5d0401acbbd997c17675a7c866cbb5cdc34fe73d`; audit SHA-256 at review was `3237c7b825b5efa2cebfed5071e8322bfc0962d2388cfdfcbe6cc0e30a20f8dc`. No Ops working changes were altered or committed.
- Built a temporary evidence map before drafting. Exact model/MPN is `1783-BMS10CL`, Series A, manufacturer part `PN-141658`; ten logical network ports comprise eight 10/100 Mbps RJ45 ports and two 10/100 Mbps RJ45/SFP combination ports. Input is 12–48 V DC Class 2/SELV, mounting DIN rail, manufacturer dimensions 91.4 × 129.5 × 116.7 mm and approximate weight 1.25 kg. No installed firmware, functional results or factory reset is claimed. The proposed ERP SKU is not presented as confirmed; public reference is the batch audit plus the 10-port identity.
- Source photos `5025-3037070_005_bms10cl-front.png` and `5025-3037070_006_bms10cl-side-label.png` were visually inspected, copied byte-for-byte to `raw-images/allen-bradley-1783-bms10cl/`, and converted to full-resolution and 480 px WebP. Image order is actual front, then label. No generated imagery or image retouching.
- Craig's supplied Seller Hub export establishes the new offer as eBay `198793096439`, A$249, quantity one. It supersedes the Ops price proposal for this public offer. Direct public eBay retrieval returned an error page; commercial facts are attributed to the supplied export.
- Matched all 39 export offers by exact eBay ID. Updated 13 existing prices and the 1734-PDN quantity (four → one) consistently across cards, offers, metadata and JSON-LD. All 31 available pages now match the export's prices and displayed quantities. The other eight export offers are IT stock outside the existing catalogue scope. No eBay prices, ERP balances or transaction terms were changed.
- Identified a separate missing automation page from Ops: 1794-AENT/B factory-labelled FW 4.3 group, item `198768090709`, owner-reported six listed units on 3 November. It is absent from this export, so current commercial facts remain unconfirmed. All LabTech offers present in the export have pages. Do not conflate this missing group with the retained sold factory-FW-4.004 page.
- Factual/editorial review confirms that the new page, card, SEO and structured data share the same identity, physical-condition scope, inclusions and current offer. New technical/numeric claims trace to the evidence map. Automated comparison confirms that the 13 price-only pages preserve their prior technical copy exactly. The PDN title was shortened to meet the validator's title-length rule and revision-group tracking was removed from its current-stock description.
- Source gaps and the pre-existing Parker PPS1 technical-copy/Ops conflict are explicitly recorded in [the reconciliation report](CATALOGUE_RECONCILIATION_2026-11-14.md). No new technical claims were introduced on legacy price-only pages.
- `tools/check_site.py` in normal/publication modes, the 31-offer price/quantity/card comparison, sitemap XML parsing, original-image equality and `git diff --check` pass. HTML Validate 11 passes catalogue-wide with its `long-title` rule disabled; the default rule additionally flags five pre-existing titles on unchanged pages. The new and updated PDN titles meet the 70-character limit.
- Desktop/mobile browser rendering could not be completed: the computer-use service reports no browsers. Existing responsive layout is reused, source photographs were visually inspected and static checks pass, but no rendered-layout sign-off is claimed. Work remains local; no commit, push, deployment or hosting/DNS changes.


## Allen-Bradley POINT I/O catalogue additions — 2 November 2026

- Refreshed the durable Ops source to commit `9f6a652` and grounded the six added offers in their matching audit, approved listing and pricing records. The batch is limited to automation equipment; the recently listed AAEON and Dell IT equipment remains outside the catalogue.
- Added permanent pages and current-stock cards for Allen-Bradley 1734-IT2I, 1734-IE2V, 1734-IB4, two distinct 1734-OB4E firmware groups and 1734-PDN. The public offers are: 1734-IT2I at A$129.95 each, quantity 2, eBay `198759305956`; 1734-IE2V at A$99 each, quantity 2, eBay `198763661938`; 1734-IB4 at A$25 each, quantity 3, eBay `198763694350`; 1734-OB4E Series A firmware 1.004 at A$35, eBay `198763681581`; 1734-OB4E Series C firmware 3.014 at A$35, eBay `198763673653`; and 1734-PDN at A$69.95 each, quantity 4, eBay `198764431217`.
- Buyer-facing identity, configuration and verification language stays within the durable evidence. Each module or assembly completed the recorded 24 V DC power-up and status-indicator check. Representative revision and firmware values are clearly scoped for the grouped 1734-IE2V and 1734-IB4 offers. The two 1734-OB4E revisions have separate URLs so their Series and firmware identities remain exact.
- The 1734-IT2I offer contains two bare thermocouple input modules and records the observed brown discolouration across the upper front strip; mounting bases and cold-junction compensation terminal blocks are not included. Each 1734-PDN sale unit is a complete assembly with base, five-position DeviceNet connector and eight-position removable terminal block; the Series B Revision A01/A02 units are intentionally grouped.
- Preserved the selected actual-item PNG sources in six product-specific `raw-images/` directories and generated full-size and 480 px WebP derivatives for the catalogue. No stock, generated or unrelated photography is used.
- Catalogue cards, detail pages, SEO metadata and Product/Offer structured data agree on exact MPN, series/firmware where applicable, supplied configuration, current price, available quantity and eBay destination. The available-equipment count is now 30, alongside two retained sold records.
- The generated sitemap contains 33 URLs: the homepage, 30 current product records and two retained sold records. Normal and publication checks pass across all 33 HTML pages; sitemap and SVG XML parsing, HTML validation for the six new routes and `git diff --check` pass. Desktop and true 390 px mobile renders of every new detail page and the updated catalogue index were visually reviewed; actual-item image framing, long identifiers, offer hierarchy, gallery layout and responsive tables are clean.

## Allen-Bradley 1794-AENT/B sold-state update — 2 November 2026

- Craig confirmed that all five Allen-Bradley 1794-AENT/B Series B, factory-FW-4.004 units have sold. The permanent product URL and its actual-item photography, identity, condition and verification record are retained.
- Removed the group from current stock and moved it to the sold-equipment section. The available-equipment count is now 24, with two retained sold records.
- Changed the page and Product/Offer structured data to sold state, removed the active purchase action and current-sale wording, and retained A$199 each only as the last asking price per unit. The former eBay destination remains solely as structured offer provenance.
- Normal and publication site checks pass across all 27 HTML pages; sitemap and SVG XML parsing and `git diff --check` pass. Desktop and true 390 px mobile renders of the updated product record and the two-card sold-equipment section were visually reviewed; sold state, pricing labels, card layout and responsive wrapping are clean.

## Current eBay price reconciliation — 2 November 2026

- Reconciled the operator-supplied active-listings export by exact eBay item ID against every available BenchSpec catalogue offer. All 25 catalogue offers represented in the export retain the correct eBay destination and available quantity.
- Updated 12 mismatched public prices: Swagelok 6LV-CW4BW4 A$329 → A$229; Perma Pure FC125-240-5MP A$650 → A$550; Spirax Sarco FA-150 A$525 → A$325; Infinity Fluids PTC-12-20-1P A$1,295 → A$950; Infinity Fluids CRES-ILB-12-0010-K-XP-PTC A$1,295 → A$995; Thomas 118ZC20/24UV A$449 → A$349; Allen-Bradley 1783-BMS20CL A$495 → A$390; Domel 497.3.230 A$549 → A$349; Allen-Bradley 1794-AENT FW 4.004 A$299 → A$199; Allen-Bradley 1734-AENT A$229 → A$149; and both 1734-232ASC firmware groups A$54.95 → A$54.90 each.
- Applied each price to the homepage card, visible product offer, Product/Offer structured data and price-bearing metadata/descriptions. Product identity, condition, technical claims, photography, quantity, availability and eBay URLs are unchanged. Updated the 12 affected catalogue-review dates to 2 November 2026.
- Six active eBay offers in the export do not yet have BenchSpec catalogue pages: AAEON BOXER-6614-C5-CS-W002, Dell PowerVault MD1200, Overland SnapServer DX2, Dell OptiPlex 7040 SFF, Dell OptiPlex 7450 AIO and Allen-Bradley 1734-IT2I. They remain outside this price-only site reconciliation pending the normal Ops evidence/page workflow.
- Automated item-ID reconciliation reports 25 matched catalogue offers with no price or quantity mismatches; all 25 homepage-card prices match their Product/Offer structured prices. Normal and publication checks pass for all 27 HTML pages, sitemap XML and `git diff --check` pass, and no superseded price remains in the affected pages. Desktop and true 390 px mobile renders of the homepage and representative expanded, legacy and compact product-page layouts were visually reviewed; price prominence, wrapping and surrounding layout remain clean.

## Allen-Bradley POINT I/O catalogue additions — 29 October 2026

- Reconciled the user-supplied eBay set against refreshed Ops commit `2ec03ef129f90b5cbc2b6113e5c54ed7d164d371` and the existing catalogue. The requested 1734-ADN firmware 3.001, 2.006 and 2.008 pages were already present with their corrected eBay destinations. Added the four missing offers: 1734-TB Series A, 1734-AENT Series A firmware 3.007, and separate 1734-232ASC Series C firmware 4.001 and 4.002 pages.
- Grounded identity, condition, configuration, quantities, completed checks and technical context in Ops audits `5027-3037070-1734-TB`, `5027-3037070-1734-AENT` and `5027-3037070-1734-232ASC`, plus their retained live-listing records. No technical claim was added from ad-hoc web research.
- Current public offers are: 1734-TB at A$49 each, six unopened-carton units, eBay `198743841853`; 1734-AENT at A$229, one used unit, eBay `198750828723`; 1734-232ASC firmware 4.001 at A$54.95 each, quantity 21, eBay `198753925131`; and firmware 4.002 at A$54.95 each, quantity 8, eBay `198753927515`.
- Buyer-facing verification language follows the durable evidence: 1734-TB identity and intact unopened-carton condition were verified externally; the 1734-AENT was powered at 24 V DC and established Ethernet link and ping response at `192.168.1.101`; both 1734-232ASC groups powered on with the Module Status indicator green. No broader commissioning, serial-communication or calibration claim is made.
- Preserved seven selected actual-item source images under product-specific `raw-images/` directories and generated full-resolution and 480 px WebP assets. Pages and catalogue cards use only the corresponding Ops photographs; no stock or generated image is used.
- Catalogue cards, detail pages, SEO metadata and Product/Offer structured data agree on exact MPN, firmware, supplied hardware, quantity, price and eBay destination. The available-equipment count is now 25.
- The sitemap now contains 27 URLs: the homepage, 25 available product records and the retained sold record. Normal and publication site checks pass for all 27 HTML pages; sitemap and SVG XML parsing and `git diff --check` pass. Desktop and true 390 px mobile renders of the homepage and all four new detail-page variants were visually reviewed; image treatment, offer hierarchy, long identifiers and technical tables render cleanly.

## Allen-Bradley 1734-ADN firmware-group catalogue additions — 27 October 2026

- Reconciled the catalogue against refreshed Ops commit `8eefdd0d07b1307cded42d85657f82b282d2e889`, audit `5027-3037070-1734-ADN`, after the firmware grouping, supplied configuration and approved photography changed. The catalogue now has separate permanent pages for firmware 3.001, 2.006 and 2.008.
- The firmware 3.001 offer contains seven Series B / Revision A01 adapters with single-entry 5-pin DeviceNet plugs. The corrected firmware 2.006 group contains three Series B / Revision A01 adapters with dual-entry plugs. The newly separated firmware 2.008 offer contains one Series B / Revision A01 adapter with a dual-entry plug. Every sale unit also includes one compatible 8-terminal removable field-power plug.
- All eleven sale units passed the documented basic 24 V DC power and LED-status check. Buyer-facing copy states that completed check directly without adding the audit's routine unperformed DeviceNet-communications boundary. No refurbishment or broader functional certification is implied.
- All three offers publish the operator-approved A$69.95 asking price. Operator-corrected eBay destinations are `198748555011` for firmware 3.001, `198748555953` for firmware 2.006 and `198748763453` for firmware 2.008. Transaction-specific delivery, returns and warranty terms remain referenced only on eBay.
- Six selected actual-item PNG sources from the refreshed durable Ops record are preserved under the matching `raw-images/` directories. Full-resolution and 480 px WebP derivatives replace the superseded photography. The firmware 3.001 and 2.006 pages use approved complete-configuration images. The firmware 2.008 page uses its actual-unit identity image plus the operator-approved firmware 2.006 front view as a clearly labelled representative image of the identical dual-entry supplied configuration.
- The confirmed ERPNext SKUs remain `BS-AB-1734-ADN-FW3001` and `BS-AB-1734-ADN-FW2006`. The firmware 2.008 ERPNext Item was still pending in the refreshed Ops record, so its public page uses audit reference `5027-3037070-1734-ADN` rather than presenting the proposed SKU as posted.
- Catalogue cards, detail pages, SEO metadata and Product/Offer structured data agree on exact MPN, firmware, plug configuration, A$69.95 price, corrected quantity, condition and eBay destination. The sitemap contains 23 URLs: the homepage, twenty-one available product records and the retained sold record.
- Normal and publication site checks pass for all 23 HTML pages, and `git diff --check` passes. Desktop and mobile renders of all three affected detail pages and the updated homepage were visually reviewed; H1 wrapping, lead-image treatment, cards, offer panels and technical tables render cleanly.

## Parker Finite S1R-6C04-023 price update — 19 October 2026

- Updated the operator-approved public asking price for Parker Finite S1R-6C04-023 / `BS-PARK-002` from A$449 to A$349.
- Applied the new price consistently to the homepage card, product metadata, visible offer and structured Offer. Quantity, availability, eBay destination, photography, technical details and condition record are unchanged.
- Updated the catalogue review date and sitemap last-modified date to 19 October 2026. This change affects the catalogue only; it does not modify eBay item `198702527053`.

## Infinity Fluids PTC-12-20-1P price update — 18 October 2026

- Updated the operator-approved public asking price for Infinity Fluids PTC-12-20-1P / `BS-INFI-001` from A$1,995 to A$1,595.
- Applied the new price consistently to the homepage card, product meta description, visible offer and structured Offer. Quantity, availability, eBay destination, photography, technical details and condition record are unchanged.
- Updated the catalogue review date and sitemap last-modified date to 18 October 2026. This release changes the catalogue only; it does not modify the eBay listing.

## Allen-Bradley 1794-AENT/B catalogue addition — 18 October 2026

- Added `/products/allen-bradley-1794-aent-fw4004/` and the corresponding available-equipment card for the factory-labelled FW 4.004 group, SKU `BS-AB-1794-AENT-B-4004`, audit `5038-3037070-FW4004`.
- The page is grounded in the durable Ops audit and listing record: Allen-Bradley / Rockwell Automation `1794-AENT`, Series B, factory firmware label 4.004, single 10/100 Mbps RJ45 EtherNet/IP interface, support for up to eight FLEX I/O modules, 24 V DC input and five interchangeable 2022-production units sold individually.
- eBay item `198723735784` was matched to the listing notification for “Allen-Bradley 1794-AENT FLEX I/O EtherNet/IP…”. The notification confirms the listing went live on 18 October 2026; quantity 5 and sale-unit treatment follow the completed Ops record. Craig subsequently set the current public asking price to A$299 per unit. Current delivery, returns and warranty terms remain on eBay.
- Condition and verification copy records clean used condition, factory reset, 24 V DC power-up and successful per-unit access to the built-in Rockwell web diagnostics over Ethernet. The page states the material boundary that this was not a commissioned PLC I/O session.
- Four retained actual-item sources from the Ops record were copied unchanged under `raw-images/allen-bradley-1794-aent-fw4004/` and encoded as full-size and 480 px responsive WebP assets: two front views, one Series B / FW 4.004 label view and one representative Rockwell diagnostic capture. No stock or generated imagery is used.
- Homepage card, detail page, SEO metadata, Product/Offer structured data, eBay destination, A$299 per-unit price and five-unit availability agree. The sitemap now contains 19 URLs. Both normal and publication site checks, sitemap/SVG XML parsing and `git diff --check` pass.
- Desktop and 390 px mobile renders of the homepage and detail page were visually reviewed in installed browsers. H1 wrapping, image treatment, gallery captions, offer prominence and the mobile technical table are clean. This release changes the catalogue only; it does not modify the eBay listing.

## Parker PPS1-1C1-RWL catalogue addition — 10 October 2026

- Added `/products/parker-pps1-1c1-rwl/` and the corresponding available-equipment card for Parker PPS1-1C1-RWL / `BS-PARK-001`, audit 13019.
- The operator supplied the live eBay destination `https://www.ebay.com.au/itm/198702628622` and screenshots confirming the BenchSpec listing title, used condition, one available unit and A$129 asking price. Transaction-specific postage, delivery, returns and warranty terms remain on eBay.
- Identity and physical observations are grounded in the 10 October audit: exact MPN PPS1-1C1-RWL, 3–10 PSI range, 250 PSI maximum-pressure marking, integral leads and capped process connection. At the operator's explicit direction, the public page records the affirmative visual verification only and omits a functional-test limitation; this is a documented exception to the catalogue guide and the site's otherwise general verification-limit check.
- Configuration details were cross-checked against the supplied live listing and PPS1 product data: rising-pressure actuation, SPDT contacts, 1/4 inch NPT male connection, 18-inch leads, 6 PSI factory calibration setting, ±1 PSI or 5% tolerance, 10–20% deadband, 3 A at 125 V AC / 2 A at 30 V DC resistive rating and −40°C to 105°C operating range.
- The single actual-item audit photograph was copied unchanged to `raw-images/parker-pps1-1c1-rwl/`. Full-resolution and 480 px responsive WebP files were encoded without retouching, generated imagery or substitute photography.

## Parker Finite S1R-6C04-023 catalogue addition — 10 October 2026

- Added `/products/parker-finite-s1r-6c04-023/` and the corresponding available-equipment card for Parker Finite S1R-6C04-023 / `BS-PARK-002`, audit 13022.
- The operator supplied the live eBay destination `https://www.ebay.com.au/itm/198702527053` and screenshots confirming the BenchSpec listing title, used condition, one available unit and A$449 asking price. Purchase, current delivery, returns and warranty terms remain on eBay.
- Product identity and condition are grounded in the 10 October audit under `../bs-ops`: exact MPN S1R-6C04-023, body marking 14SX, 5000 PSIG label, capped ports, very clean condition, measured 120 × 70 × 70 mm size and 530 g weight. The page states the completed visual checks and the specific boundary that no pressure or flow test was performed and the unit was not dismantled.
- Manufacturer configuration facts were cross-checked against Parker's official high-pressure-filter catalogue and the live listing: 316 stainless construction, 1/4 inch NPT ports, Grade 6 C-media element, 04-023 element size, fluorocarbon seals and 350°F maximum temperature for the C-media configuration.
- All four actual-item audit photographs were copied unchanged to `raw-images/parker-finite-s1r-6c04-023/`. Full-resolution WebP files were encoded at quality 86 and 480 px responsive variants at quality 82; no retouching, generated imagery or substitute photography was used.
- Replaced the lower-end and upper-port web assets after the operator updated audit photographs 003 and 004 with tighter square crops. The raw copies, full-resolution WebP files, responsive variants and declared image dimensions were updated together; the overview and label photographs were unchanged.
- Removed “excluding postage” from every catalogue price label. BenchSpec now states the item price only and directs buyers to eBay for current transaction-specific postage and delivery terms; it does not characterise postage as free, included, excluded or separately charged.

## Swagelok SS-DLTW4 price update — 9 October 2026

- Updated the operator-approved public asking price for Swagelok SS-DLTW4 / BS-SWAG-001 from A$399 to A$349 per unit.
- Applied the new price consistently to the homepage card, product metadata, Open Graph description, visible offer and structured Offer. Quantity, availability, eBay destination, photography and condition record are unchanged.

## Current TSI 4140D catalogue addition — 2 October 2026

- Added the permanent `/products/tsi-4140d/` page and homepage entry for TSI 4140D / 4100 Series thermal mass flow meter kit, BenchSpec reference `BS-TSI-001`, audit 13021, serial 41401415012.
- The exact supplied eBay destination `https://www.ebay.com.au/itm/198681454259` was matched on the public BenchSpec storefront to the title “TSI 4140D Thermal Mass Flow Meter 0.01-20 L/min Kit Calibration Cert” and current A$750 asking price. The catalogue records one available unit and keeps current delivery, returns and warranty terms on eBay.
- Product facts and verification wording follow the completed 27 September audit in `../bs-ops`: 0.01–20 Std L/min, air/oxygen/nitrogen, 1/4-inch tube connections, power-up and basic clean-air response at approximately 0.009 Std L/min with no intentional flow and approximately 2.67 Std L/min with low-pressure clean air. The visible condition wording records this as a functional response test and dates the matching TSI factory calibration certificate to 8 April 2014.
- Range, calibrated gases and connection size were cross-checked against TSI's official Model 4140 product page and 4140/4143 operation manual. The catalogue does not convert historical manufacturer accuracy specifications into a current accuracy claim for this item.
- The matching TSI factory certificate is dated 8 April 2014 and recalibration was due April 2015. The page does not claim current calibrated accuracy. Craig confirmed on 2 October 2026 that the compatible 7.5 V DC, 1 A centre-positive power supply used for audit power-up is included; it is identified as non-original and is now recorded consistently in the visible inclusions and structured product description.
- The three operator-selected actual-item photographs from `/Users/craigbeveridge/Evo/BenchSpec/Lot031/TSI 4140/` were preserved under `raw-images/tsi-4140d/` and converted into full-size and 480 px WebP assets. They show the instrument front, rear identity/serial and powered airflow response. No additional audit, stock or generated images are used.
- `python3 tools/check_site.py` and `python3 tools/check_site.py --publication` pass for all 12 HTML pages. The new product route and primary image both return HTTP 200 from the local static server; page-specific title, Open Graph fields and eBay destination were confirmed in the served HTML. Sitemap XML, JSON-LD parsing, preserved-source checks and `git diff --check` pass. No deployment or eBay change is included.

## Current CRES audit refinement — 27 September 2026

Branch: `feat/cres-audit-refinement`, created from current `main`. This bounded update revises only the published Infinity Fluids CRES-ILB-12-0010-K-XP-PTC / BS-INFI-002 heater record and its homepage catalogue summary from the completed BenchSpec audit; it does not alter the price, eBay destination, photographs, layout or other products.

- The record now states the observed clean specialist-surplus condition, the approximately 15 Ω heater-element measurement, protective-earth continuity, isolation from heater conductors to earth by standard multimeter, and verified Type-K thermocouple continuity and temperature response.
- The specific process boundary is retained in its current audited form: the heater has not been energised under process load; Infinity specifies appropriate liquid/gas flow and control conditions for powered operation. The matching PTC controller remains a separate offer and has not been operated with the heater under process conditions.
- Overall dimensions (approximately 430 × 120 × 150 mm) and weight (approximately 2.8 kg) are now recorded in the page and its structured data. Visible copy, metadata, Open Graph text and Product/Offer JSON-LD agree; Schema.org `UsedCondition`, A$1,495 and eBay item `198659547917` are unchanged.
- `python3 tools/check_site.py` and `python3 tools/check_site.py --publication`: pass for all 11 HTML pages after the refinement. `git diff --check`: pass. No merge, deployment, DNS or eBay listing change is included.

## Current PTC audit refinement — 27 September 2026

Branch: `feat/ptc-audit-refinement`, created from `main` after the CRES audit refinement. This bounded update revises only the published Infinity Fluids PTC-12-20-1P / BS-INFI-001 controller record and its homepage catalogue summary from the completed BenchSpec audit; it does not alter pricing, eBay destination, photography, layout or unrelated products.

- The record now states the observed exceptionally clean specialist-surplus condition, intact factory wiring and labels, and no evidence of previous field installation, terminal connection or conduit/cable-entry modification.
- The isolated RKC REX-C100 PID controller was functionally checked for normal power-up, open-sensor detection and Type-K input-channel response at approximately 22 °C ambient; its original wiring was restored after testing. No broader panel or heater-pair test is claimed.
- Technical specifications now record the 120 V AC supply, FLA 8 A marking, Type-K / 0–400 °C / SSR controller configuration, GOLD SAH4825D relay, Fuji Electric SC-E04 contactor, Eaton B20 breaker, Type-K connection and Wiegmann enclosure. Visible copy, metadata, Open Graph text and Product/Offer JSON-LD agree; Schema.org `UsedCondition`, A$1,995 and eBay item `198658139207` are unchanged.
- `python3 tools/check_site.py` and `python3 tools/check_site.py --publication`: pass for all 11 HTML pages after the refinement. `git diff --check`: pass. No merge, deployment, DNS or eBay listing change is included.

## Current batch — Lot 31 follow-on, 25 September 2026

Branch: `feat/lot31-catalogue-batch-2`, created from `origin/main` at `c7d788cb309c979fcc79a1aecc8d5959583837c3`. This deliberately remains a hand-authored static extension; no product-data layer, generator, framework or application script was added.

### Published page

- **Swagelok 6LV-CW4BW4 316L VAR Check Valve** — `BS-SWAG-002`, audits 31002 / 31003, at `/products/swagelok-6lv-cw4bw4/`. Seven individually packaged units are offered at A$329 each, using the exact supplied eBay destination: `https://www.ebay.com.au/itm/198645692654`.
- Facts are grounded in the Lot 31 audit: 316L VAR construction, 1/4 inch butt-weld connection, individual bags, protective caps and original packaging; five units are marked SC-11. The page does not call the package factory sealed or infer a functional result. It states the positive known condition first, then the recorded boundary: “Packaging seals have been intentionally preserved. No functional or pressure testing has been performed.”
- Actual photographs are preserved at the top level of `raw-images/` as `swagelok-check-valve1.jpg`, `swagelok-check-valve2.jpg` and `swagelok-check-valve3.jpg`, outside the deployed tree. The deployed WebP derivatives use only those supplied originals. No archive-subfolder, eBay, stock or generated image is used.

### Resolved photo evidence — 25 September 2026

The operator added matching actual-item photography directly to `raw-images/`, resolving the earlier follow-on blockers. Four hand-authored pages are now published with only those supplied direct-folder sources:

- **Swagelok SS-DLTW4** — `BS-SWAG-001`, 2 units, A$399 each, eBay `198644297312`.
- **Swagelok PGI-63S-PG300-LA01** — `BS-SWAG-003`, 1 unit, A$175, eBay `198644415676`.
- **OMEGA PX2300-0.5BDI** — `BS-OMEG-001`, 2 units, A$425, eBay `198645489207`.
- **SensorTechnics CTU7001GY7C2** — `BS-SENS-001`, 4 units, A$139.95, eBay `198645692654`.

The full original supplied WebP files remain outside `site/` in `raw-images/`; deployed assets are derived only from them. No archive-subfolder or substitute imagery is used. All four pages use the audit-recorded, item-specific verification boundary and do not imply pressure, electrical, calibration, loop or functional testing.

This record treats the user-supplied exact URLs as the approved eBay destinations. eBay’s public pages returned an access/error challenge during this pass, so no challenge was bypassed. The public prices/title-to-URL matches used here are those previously read from the live BenchSpec store and are retained only for the published check-valve offer.

### Validation — current follow-on batch

- `python3 tools/check_site.py` and `python3 tools/check_site.py --publication`: pass for all 11 HTML pages. This covers local assets, internal links, canonical/sitemap consistency, Product/Offer JSON-LD, visible/structured identifier and price agreement, availability and the explicit verification boundary.
- The Nu HTML checker (`html5validator`) passes all five follow-on product pages: Swagelok 6LV-CW4BW4, Swagelok SS-DLTW4, Swagelok PGI-63S-PG300-LA01, OMEGA PX2300-0.5BDI and SensorTechnics CTU7001GY7C2. JSON-LD parses for all pages, and sitemap plus both SVGs parse with `xmllint`.
- Local Chrome checks at 390 px and 1440 px pass for all five follow-on product pages: each returns HTTP 200, has decoded actual-item images and one eBay purchase action, and has no horizontal overflow.
- A disposable sold-state rehearsal passes the publication checker independently for all five follow-on pages: each product remains indexed, its Offer becomes `SoldOut`, its purchase action/current-stock card is absent, and its technical content, photographs and sitemap entry remain. The committed pages remain available.
- `git diff --check`: pass. No deployment, merge, DNS, eBay listing or other external system was changed.

## Historical / previous batch — 25 September 2026

Branch: `feat/lot31-catalogue-batch-1`, created directly from fetched `origin/main` at `f8df5ffaf60520e2732c230e975ef6b1d1f0074b`. The old diverged `feat/catalogue-v1` was not merged or cherry-picked. Only the approved four-product batch, its current actual-item photographs, associated homepage/sitemap/cross-links, and required README/checker/work records were transferred. The original dirty worktree and unrelated raw images remain untouched. A separate worktree isolates this branch.

### Scope and factual corrections

- Four new hand-authored product pages: Infinity PTC controller, Perma Pure humidifier, MAG-VIEW flow meter and Spirax Sarco drain trap. The original CRES heater remains available; all five pages and the homepage receive the requested editorial/shipping review. No catalogue expansion beyond these items.
- Perma Pure source correction supplied by Craig on 25 September: the units are **not capped**. Earlier closure/protection claims are withdrawn, not replaced with another inference. Current wording records very good physical condition with minimal signs of prior use; model and serial numbers verified; physical condition inspected; kept dry. The specific boundary remains: “Units have not been dismantled, wetted or pressure-tested.”
- Lot 31 physical appearance does not establish an unused history. All item-level descriptions use observed physical condition, followed by recorded verification and the specific functional-test boundary. Unsupported history implications have been removed from cards, visible copy, metadata and JSON-LD. The general BenchSpec brand descriptor is not a condition claim about these items.
- MAG-VIEW: model, ratings and serial numbers verified; physical condition inspected. Dry condition and the explicit flow-test boundary are retained. One original MVM-Q user's guide is recorded with the stock; allocation is not fixed. The page refers buyers to the eBay listing for the inclusions supplied with the selected unit, without promising a guide with each meter.
- Spirax: excellent physical condition with minor handling marks. Protective caps and exact pressure/temperature ratings are retained. Wet or pressure testing has not been performed; ports remain capped.
- Both Infinity pages retain the 120 V safety warning and process-testing limitation. Related-equipment cross-links state that the controller and heater are separate offers from the same lot and have not been functionally tested together.
- Removed repetitive quantity/pricing captions and mechanical inspection prose. Count: “5 equipment listings”. Image dimensions, responsive descriptors and Open Graph image dimensions match the operator-supplied processed photographs.
- International shipping is affirmative under Craig's stated operating policy: “Stock in Melbourne, Australia · Ready for international shipping” or the corresponding full sentence. No free-shipping, logistics-cost, warranty or destination-specific promise was added. These instructions supersede older shipping guidance; README records the rule for subsequent Lot 31 work.
- Plain static HTML/CSS, logo/tagline, navy/white design, contact/ABN, eBay handoff and sold-page behaviour are preserved. No new architecture, application scripts, dependencies or tracked generation/QA tooling.

### Evidence and public offers

Original batch facts were drawn from `cbeveridge68/erpnext-ops` revision `5cafd9b3d7a4f873d10cbaa65f81d5add254cf8f`: `benchspec/auctions/grays lot31/BenchSpec_Lot31_Audit.csv` (blob `a1e0c991f08e95d820e76b3972807234043ef478`) and `Lot31_Pricing_Strategy_2026-09-17.md` (blob `b9fa7881478ae512e8a44a13c3b9890fd461b873`). Craig's subsequent factual corrections, public-price approvals and shipping policy govern this batch. No completed testing is inferred from a testing plan; private commercial figures are not published.

The live [BenchSpec eBay store](https://www.ebay.com.au/str/benchspec) returned HTTP 200 in Chrome on 25 September and positively identified all five exact item links, model titles and public asking prices below. The CRES item page was also readable. The other direct item pages could not be independently retrieved by the web reader; no access challenge was bypassed. Quantities and serials remain the audited values, not a claim that the store index exposes remaining quantity. Local evidence is retained in ignored `.qa/ebay-offer-evidence.json`.

| Product | SKU / audit | Quantity | Public asking price | Exact eBay item |
| --- | --- | --- | --- | --- |
| Infinity Fluids CRES-ILB-12-0010-K-XP-PTC | BS-INFI-002 / 13020 | 1 | A$1,495 | [198659547917](https://www.ebay.com.au/itm/198659547917) |
| Infinity Fluids PTC-12-20-1P | BS-INFI-001 / 13014 | 1 | A$1,995 | [198658139207](https://www.ebay.com.au/itm/198658139207) |
| Perma Pure FC125-240-5MP | BS-PPUR-001 / 31006 | 2 | A$745 each | [198644525062](https://www.ebay.com.au/itm/198644525062) |
| MAG-VIEW MVM-050-Q | BS-MAGV-001 / 13011 | 2 | A$400 each | [198645719640](https://www.ebay.com.au/itm/198645719640) |
| Spirax Sarco FA-150 / 71497 | BS-SPIR-001 / 13013 | 1 | A$525 | [198646864549](https://www.ebay.com.au/itm/198646864549) |

### Current photo sources

The following originals are preserved directly in `raw-images/`, outside the deployed tree. Current processed exports take precedence over older timestamped copies. WebP full-size quality 86 and 480 px quality 82 derivatives preserve their framing; no substitute/generated imagery is used. CRES assets and its original sources are unchanged from main.

| Product / web asset | Current top-level source |
| --- | --- |
| Infinity controller / `overview.webp` | `controller1-overview.jpg` |
| Infinity controller / `interior.webp` | `controller2-interior.jpg` |
| Infinity controller / `enclosure.webp` | `controller3-enclosure.jpg` |
| Infinity controller / `manual.webp` | `controller4-manual.jpg` |
| perma-pure-fc125-240-5mp / `overview.webp` | `perma-pure-humidifier1-overview.jpeg` |
| perma-pure-fc125-240-5mp / `serial-011.webp` | `perma-pure-humidifier2-serial-011.jpeg` |
| perma-pure-fc125-240-5mp / `serial-010.webp` | `perma-pure-humidifier3-serial-010.jpeg` |
| perma-pure-fc125-240-5mp / `pair.webp` | `perma-pure-humidifier4-pair-alternate.jpeg` |
| mag-view-mvm-050-q / `overview.webp` | `mag-view-flowmeter1-overview-processed.jpg` |
| mag-view-mvm-050-q / `packaged.webp` | `mag-view-flowmeter2-packaged.jpeg` |
| spirax-sarco-fa-150-71497 / `overview.webp` | `spirax-trap1-overview.jpeg` |
| spirax-sarco-fa-150-71497 / `ratings.webp` | `spirax-trap2-ratings.jpeg` |
| spirax-sarco-fa-150-71497 / `body.webp` | `spirax-trap3-body.jpeg` |
| spirax-sarco-fa-150-71497 / `audit-label.webp` | `spirax-trap4-audit-label.jpeg` |

The MAG-VIEW manual remains sourced from `raw-images/BenchSpec_Grays_Lot31_Audit_Images_Timestamped/2026-09-13_16-34-15_AEST_01_IMG_65B55FBA-E478-496A-BB15-75AFE4D26A4A.jpeg`. No unrelated archive images or check-valve photographs were included.

### Withheld products

- **TSI 4140D / BS-TSI-001 / audit 13021:** Craig confirmed it is not listed. Publication requires an exact live BenchSpec eBay URL and its chosen non-tested public asking price. Historical calibration dated 04/08/2014 is not current calibration; no completed functional test is recorded. The Infinite Filter 14SX remains an unverified third-party accessory, not a claimed calibrated/matched TSI component. Preserve kit, instrument, historical-calibration-label and filter photos: `IMG_2B67D908-35B9-43D7-A932-42038DC4AB82.jpeg`, `IMG_43F218E7-0F1C-44B0-B93C-770210CCF5CB.jpeg`, `IMG_C7DDB484-78EA-420F-AAD1-452D2DADFC07.jpeg`, `IMG_B3BF9F9B-9403-4822-91FE-6579BE5A3EEB.jpeg`.
- **Swagelok KPR1DRF412A20000 / BS-SWAG-004 / audit 13012:** Craig confirmed it is not listed. Publication requires an exact live BenchSpec URL and confirmed public asking price; A$649 was provisional, not a live offer. Its package intentionally remains unopened; do not infer factory-sealed condition or pressure testing. Preserve the four timestamped `2026-09-13_16-26-03_AEST_01` through `_04` package/marking photos.
- These eight originals remain in the timestamped raw-image subfolder. Neither withheld product has a public page, card, sitemap entry, structured offer or purchase action.

### Validation and final state

- `python3 tools/check_site.py` and `python3 tools/check_site.py --publication`: **PASS** for six HTML pages. Internal links/assets, canonical metadata, JSON-LD, visible price/status consistency, available-state behaviour and sitemap membership pass.
- HTML Validate: **PASS** for all six pages. `xmllint --noout` passes for `site/sitemap.xml`, `site/assets/benchspec-logo.svg` and `site/assets/favicon.svg`. `git diff --check`: **PASS**.
- Independent editorial/factual checks: **PASS**. Exact identifiers, serials, quantities, offer prices/URLs, specification tables, key safety statements and structured Offer values match the reviewed batch. Perma Pure is the sole intentional source correction: its storage record is now `Kept dry`, with no capped claim. All item copy, metadata and JSON-LD exclude unsupported unused/open-surplus/pre-owned language; published pages contain no TSI or KPR references.
- Image provenance: **PASS**. The 23 selected preserved raw originals on this branch match the reviewed worktree byte-for-byte. Independent WebP encoding checks pass for all 30 Lot 31 assets (full-size plus 480 px variants); responsive/OG dimensions match the files.
- Public offer review: **PASS**. The BenchSpec eBay store returned HTTP 200 in Chrome on 25 September and confirmed the exact five URLs, titles and public asking prices recorded above. The site button and JSON-LD URL match each confirmed item.
- Browser review: **PASS** at 390, 768 and 1440 px for homepage plus every product page. No horizontal overflow or header crowding; all images decode; full-size image and internal links resolve; mailto links, favicon and logo resolve; forward/reverse keyboard navigation, visible focus, skip links and no-JavaScript product navigation pass. Updated captures are ignored local artifacts in `.qa/final-review/`.
- Sold-state rehearsal: **PASS** independently for every published product on disposable copies. Each permanent product URL returns HTTP 200 with technical content, photos and sitemap retained; visible state/structured availability become Sold/SoldOut; active purchase action and homepage card are removed; last asking price is labelled.
- Verification-boundary regression: **PASS**, 40 cases across five product pages and both checker modes. Removing the exact visible/structured test boundary, replacing it with a bare `Untested` label or claiming successful testing fails the checker.
- Scope comparison: **PASS** against `origin/main` at `f8df5ffaf60520e2732c230e975ef6b1d1f0074b`. The branch changes only the four approved pages, their assets/raw originals, homepage/sitemap, factual cross-links, checker/README/work record and necessary editorial updates to the original heater. No TSI/KPR public page, card, sitemap entry, offer or purchase action is present.

Final branch state is ready for commit and push only; it is not merged or deployed.

### Remaining external items

The external Perma Pure eBay title still uses legacy condition terminology. The catalogue uses Craig's corrected observed-condition wording; changing the eBay listing is outside this repository task. No website publication blocker is created by that legacy title.

Hosting, DNS publication, Search Console setup and final pre-launch stock/offer recheck remain separate. No merge or deployment is performed by this batch.

## Historical first-slice record from main

Everything below is retained solely as historical evidence. Its old branch/status, shipping wording and validation statements are not the current batch state; the current record above is authoritative.

Status: first slice implemented with actual-item photographs; **not merged or deployed**. The live eBay offer recheck and separate launch checks remain outstanding. Approved by Craig on 24 September 2026, including the subsequent heading/copy/photo amendments.

Historical approved state: the header logo reads **SPECIFIED • VERIFIED** and the heater short condition reads **Used item in very clean physical condition. Visually inspected and verified complete as offered.** Visible copy, metadata, JSON-LD and `CATALOGUE_GUIDE.md` agree. Fresh normal/publication, HTML/XML and responsive/sold-state checks pass with no local validation exception. See “Historical approved-state validation” below for the authoritative results. All earlier review/validation sections are historical. Branch: `feat/catalogue-v1`; no merge or deployment.

## Objective and scope

Build a small, replaceable public catalogue for specialist technical equipment and parts. First slice: an available-stock homepage and one permanent Infinity Fluids product page. Homepage entries link to BenchSpec product pages; product pages direct purchase traffic to the existing eBay listing.

The CRES-ILB-12-0010-K-XP-PTC inline heater (BS-INFI-002 / audit 13020) is the intentionally selected first product, confirmed by Craig. It is not a substitute for the separate PTC controller.

- Branch: `feat/catalogue-v1`.
- Production origin: `https://benchspec.com.au`.
- Publishable directory: `site/`; ordinary static HTML/CSS and local product photographs, without a build step.
- Primary facts: BenchSpec audit and dated pricing records in `cbeveridge68/erpnext-ops`; never infer completed tests from a testing plan.
- Visual direction: navy header/footer and white/light neutral body, system fonts, subtle rules, compact specification tables, restrained controls, actual equipment photography and exact identification. Approved BenchSpec SVG logo with “SPECIFIED • VERIFIED”; live descriptor: Specialist technical equipment — new surplus, decommissioned and fully specified.
- No framework, application JavaScript, database, CMS, product-data layer, ERPNext integration, eBay API, checkout, search/filtering, analytics scripts, animation, stock imagery or full brand system.
- Cloudflare/DNS publication and Search Console verification are separate launch tasks. No publication is authorised by this work record itself.

## Implementation and acceptance

- [x] Hand-author homepage and the first product page with shared CSS.
- [x] Identify manufacturer/model/MPN prominently; include supported specifications, audited condition/test limits and inclusions; omit optional unknowns.
- [x] Include Melbourne location, one-unit stock status and the existing eBay destination, with source/access limits below.
- [x] Include verified actual-item photographs and validate their rendering, links and image metadata.
- [x] Use exact identifiers in title/H1/copy, unique descriptions, absolute self-canonical URLs and matching Product/Offer JSON-LD.
- [x] Supply sitemap.xml and robots.txt for the production origin.
- [x] Validate image-backed mobile/desktop rendering, keyboard access, internal links, HTML, JSON-LD consistency and canonical/sitemap consistency.
- [x] Rehearse sale: preserve product URL/HTTP 200/technical content/sitemap entry; update visible status and structured availability; remove the active purchase action and current-stock card.
- [x] Confirm mobile Lighthouse performance >=90 after the actual photographs are included. Final image-backed scores are recorded below.
- [x] Document local preview, manual product/price/status maintenance and separate launch checks.
- [x] Record validation and unresolved items here. Branch/commit and push outcome are reported in the handoff; no merge or deployment is included.

## Changes

- `site/index.html`: one-item current-stock catalogue linking to the permanent BenchSpec product page; shortened introduction and reduced introductory spacing keep the equipment prominent.
- `site/products/infinity-fluids-cres-ilb-12-0010-k-xp-ptc/index.html`: H1 contains manufacturer, exact MPN and “Inline Heater”; audited specifications/condition/inclusions, manual offer and eBay handoff, canonical and Product/Offer JSON-LD.
- `raw-images/`: four unchanged heater originals. `site/assets/infinity-fluids-cres-ilb-12-0010-k-xp-ptc/`: four full-resolution WebP images and four 480 px responsive variants. Actual-item overview, nameplate, probe and enclosure appear in the page and structured image metadata. No placeholder panels remain.
- `site/assets/site.css`: shared responsive, restrained technical presentation; visible keyboard focus and skip links; system fonts. No application JavaScript or third-party assets.
- `site/sitemap.xml` and `site/robots.txt`: production-origin crawl metadata.
- `tools/check_site.py`: existing optional dependency-free consistency checks, not a build step or product-data layer. Its `--publication` mode rejects missing required images and marked blockers. The approved finalisation amendment replaces the literal-“untested” check with the explicit process-testing boundary; no dependency or site-architecture expansion was made.
- `README.md`: preview, manual maintenance, sold-state procedure and separate launch checklist. Only `site/` is the deployable web root.

## Source evidence

Primary source: `cbeveridge68/erpnext-ops`, remote main inspected at commit [`5cafd9b3d7a4f873d10cbaa65f81d5add254cf8f`](https://github.com/cbeveridge68/erpnext-ops/tree/5cafd9b3d7a4f873d10cbaa65f81d5add254cf8f). The local `../erpnext` checkout at `3c1d8bd` was older; the newer remote audit was used. Unrelated local edits and all source records were left unchanged.

- `benchspec/auctions/grays lot31/BenchSpec_Lot31_Audit.csv`, audit 13020 / BS-INFI-002: Infinity Fluids CRES-ILB-12-0010-K-XP-PTC inline heater; 120 V, 1000 W, single phase; stainless body, electrical termination enclosure and attached wiring; separate temperature-probe assembly and lead; labelled Made in U.S.A.; very clean, service history unknown, untested. No direct 230 V connection or dry firing. The related controller is a separate item, BS-INFI-001; functional pairing is not verified.
- `benchspec/auctions/grays lot31/Lot31_Pricing_Strategy_2026-09-17.md`: public asking price A$1,495 excluding postage. Private negotiation targets/floors are not catalogue content.
- Existing public listing: [eBay item 198659547917](https://www.ebay.com.au/itm/198659547917). Search-indexed listing identifies BenchSpec, the exact model/MPN, A$1,495 and Greensborough VIC. Direct retrieval returned HTTP 403/access errors, including in a fresh browser; a live listing check is still required before launch. The visible purchase link and JSON-LD use this same destination.
- A one-time read-only stock check on 24 September 2026 corroborated one unit of BS-INFI-002, with none reserved. No ERPNext integration, writes or stock synchronisation were introduced. Price and availability must be reviewed manually before publication and when the listing changes.
- Dimensions are not recorded. The audit's approximate 1.5 kg working weight is pending scale verification and is omitted, as are other optional unknowns. No testing-plan procedure is represented as a completed test.
- The repository's original 60-image Lot31 timestamped archive supplied controller photographs, not heater photographs. The follow-up search located additional heater images under the local `Evo/PartsLab/BenchTest/Lot031/` project assets, including audit-label evidence `13020` and a matching heater nameplate. Craig then moved the selected exports into this repository's `raw-images/`; checksums confirmed the four heater exports are byte-identical to the inspected local files. That resolves the earlier photo blocker recorded in commit `790b317`.

### Selected photograph provenance

All sources below are in `raw-images/`. The exact MPN, 120 V, 1000 W, single-phase rating and Infinity Fluids Corp. marking are legible in the nameplate photograph. The overview and detail photographs show the same enclosure, body, wiring and separate probe. Separate PTC-controller images were not used or modified.

| Web asset | Source original | Original dimensions |
| --- | --- | --- |
| `overview.webp` | `IMG_51F35372-0313-4A4E-B6D3-100239975F70.jpg` | 985 × 1537 |
| `nameplate.webp` | `IMG_4D0A9114-AF7A-4A73-97B1-2A5DD999ABDA.jpg` | 1600 × 1519 |
| `probe.webp` | `IMG_D21A390C-ED98-451A-9CAF-58BDF78FC229.jpg` | 1139 × 1600 |
| `enclosure.webp` | `IMG_BE5F2EC9-0E18-4230-8E76-CC850EEB452F.jpg` | 1520 × 1600 |

Web copies were encoded using the existing `cwebp` utility (quality 86 full-resolution, 82 for 480 px variants; metadata removed). No additional retouching, cropping, generated content or substitute imagery was used. Source originals are unchanged and outside the deployed web root. Full-size image links work without JavaScript. Responsive thumbnail files are approximately 13–24 kB each; full-resolution copies are approximately 65–141 kB each. No image-processing dependency or build step was added to the project.

## Unresolved items

- No missing source photograph remains for the selected heater. Optional unverified dimensions/weight remain omitted.
- Recheck the live eBay destination, public price and stock before launch; the destination is corroborated by indexed evidence, not a successful live listing load.
- Production publication, DNS/host validation and Search Console ownership/submission remain separate launch tasks.

## Historical validation evidence — initial image-backed implementation

Checks performed on 24 September 2026 against a local static server, not the production domain:

- `python3 tools/check_site.py` and `python3 tools/check_site.py --publication`: pass for both image-backed pages. Checks local URLs/fragments/assets, canonical URLs, unique descriptions, Product/Offer consistency, visible price/status/identifiers, required images and sitemap membership. No marked publication blocker remains in the HTML. This is a static-content gate, not a replacement for the outstanding live-offer/host checks.
- HTML Validate 11.16.0: both HTML files pass. `xmllint --noout site/sitemap.xml`: pass. JSON-LD parses as JSON and matches visible content; this is not a claim that Google's live Rich Results Test has passed.
- Chrome browser checks at 320, 390, 768 and 1440 px: both pages return HTTP 200, no horizontal overflow, all actual-item images decode, internal links and full-size photo links resolve, skip links work. Desktop/mobile screenshots with the actual photography were visually inspected. Image dimensions/alt text/srcsets and structured image URLs are present; web images contain no EXIF metadata.
- Complete forward/reverse keyboard navigation and visible focus pass across all six homepage links and ten product-page links, including all four photograph links. The product H1 was asserted to read “Infinity Fluids CRES-ILB-12-0010-K-XP-PTC Inline Heater”.
- JavaScript-disabled navigation from homepage to product and the visible eBay link: pass. No application script is present.
- Sold-state rehearsal on a disposable copy with photography: publication validator passes; `Sold` and `SoldOut` agree; purchase action and current-stock card removed; product URL remains HTTP 200; photographs, technical content and sitemap remain; unknown paths return HTTP 404. Repository content remains in the verified available state.
- Mobile Lighthouse 13.5.0 with actual photography: **both pages scored 100/100/100/100** for performance/accessibility/best practices/SEO. Homepage LCP 1.2 s; product LCP 1.7 s; both CLS 0. The >=90 mobile performance target is met locally. Repeat on the production host at launch; local Python hosting does not represent production caching/compression.
- QA dependencies and generated screenshots/reports were kept outside the repository; the website has no runtime/build dependencies. The existing consistency checker is unchanged. `git diff --cached --check`: pass.

Not performed: public-host HTTP/HTTPS checks, live Google Rich Results Test, Search Console setup/submission, deployment, DNS changes or any merge to `main`.

## Historical visual refinement — review record, 24 September 2026

One restrained pass, left uncommitted on `feat/catalogue-v1` (base `3d87627`):

- Shared dark navy header/footer, white wordmark and restrained light secondary text/navigation; predominantly white body retained.
- Homepage inventory entry grouped by a subtle neutral surface and border, with the existing A$1,495 asking price (AUD, excluding postage) and unchanged availability indicator.
- Lower homepage explanation combined into one compact paragraph. Product image/offer/specification hierarchy retained; complete product HTML and both pages' head/SEO content verified byte-for-byte unchanged.
- No catalogue expansion, architecture, content-model, tooling, application-script or deployment changes. Unused controller originals remain untouched.
- Publication checker, HTML validation, 320/390/768/1440 px browser checks, image/link checks, keyboard navigation and sold-state rehearsal pass. Navy-frame text contrast is 8.44:1 or higher. `git diff --check` passes.
- Desktop screenshots captured at 1440 px and visually inspected: `.qa/visual-refinement/homepage-desktop.png` and `.qa/visual-refinement/product-desktop.png`. These are local ignored review artifacts, not website assets.
- No new Lighthouse run for this visual-only pass; the image-backed scores above belong to the preceding `3d87627` implementation.

Awaiting visual review before committing this pass. No push, merge or deployment performed.

## Historical positioning pass — review record, 24 September 2026

Applied on `feat/catalogue-v1`, preserving the preceding uncommitted visual pass:

- Broader BenchSpec descriptor on both headers; homepage H1 “Specialist technical equipment” and the requested stock-in-Melbourne/international-shipping introduction. Section/navigation labels now say “Available equipment”; the count says “01 item available”.
- Heater primary condition is “Used · Visually inspected”. Detailed copy states that BenchSpec has confirmed the model, ratings, included components and visible condition, while functional operation remains untested under the fluid, flow and control conditions required for proper operation. Service-history and compatibility limits remain explicit. No refurbishment or successful functional-test claim was introduced.
- Added “Condition and warranty are stated per item.” The heater directs buyers to eBay for current purchase, delivery, returns, warranty and destination-specific shipping terms; no item warranty or blanket returns promise was invented.
- International-shipping basis: the [indexed BenchSpec eBay offer](https://www.ebay.com.au/itm/198659547917), retrieved on 24 September, shows Australia Post International Standard and delivery to a US destination. This supports “International shipping available”, not guaranteed worldwide coverage. Direct-page access still returned an error; destination eligibility and current terms must be rechecked at launch.
- Existing title/description strings were aligned with visible positioning/condition; SEO mechanisms, exact product title/H1, canonicals and JSON-LD structure are unchanged. JSON-LD changes are limited to descriptive and test-status wording; Offer, price, currency, stock, URL and image fields remain unchanged.
- CSS changes for this pass are confined to header padding, descriptor width/line-height and flex sizing so the longer descriptor wraps without crowding navigation. No page sections, photo treatment, navy/white identity, architecture, tooling, sitemap or robots changes.

Validation: existing publication checker and HTML Validate pass; sitemap XML and `git diff --check` pass. Browser checks at 320/390/768/1440 px, full forward/reverse keyboard navigation, image/link loading, JavaScript-disabled navigation and sold-state rehearsal pass. Additional 390/768/1440 px assertions confirm header separation and correct revised wording. Page sections/links/images and schema structure were compared with the pre-positioning files; tools, sitemap, robots and image assets were verified unchanged from HEAD.

Final review screenshots are in `.qa/final-positioning/`: `homepage-desktop.png`, `homepage-mobile.png`, `product-desktop.png`, `product-mobile.png`, plus both tablet views. All six were visually inspected; no overflow or header crowding was found. These remain local ignored artifacts outside `site/`.

Mobile Lighthouse 13.5.0 rerun: both pages score 100/100/100/100 for performance/accessibility/best practices/SEO. Homepage LCP 1.2 s; product LCP 1.7 s; both CLS 0. These are local results, not production-host measurements.

Both refinement passes remain uncommitted for final visual review. No catalogue expansion, push, merge or deployment performed.

## Historical copy refinement — review record, 24 September 2026

Applied the final requested wording on `feat/catalogue-v1`, preserving all preceding uncommitted refinements:

- Both header descriptors now read “Specialist technical equipment — new surplus, decommissioned and fully specified”. The homepage H1, “Available equipment” heading and global-availability introduction remain unchanged. The catalogue note uses the exact requested shorter wording.
- The detailed heater condition now reads: “Very clean physical condition. BenchSpec has confirmed the model, ratings, included components and visible condition. Functional operation has not been tested under process conditions.” Removed the controller/process compatibility sentence without adding another disclaimer. The specific recorded unknown service history remains.
- Electrical and handling copy now reads: “120 V equipment. Do not connect directly to Australian 230 V mains. Functional testing requires appropriate fluid flow and control conditions.” The primary condition remains “Used · Visually inspected”; no successful functional testing or refurbishment is implied.
- Aligned only the existing homepage meta-description text and Product description/test-status strings with the revised copy. Product/Offer structure, identifiers, price, availability, eBay destination, canonical URLs and image fields remain unchanged.
- Recorded the general catalogue rule in README maintenance guidance: state identified facts, visual inspection, actual functional testing if any, and specific material limitations; avoid hypothetical untested scenarios unless directly relevant to safe use or accurate representation.
- No CSS or layout adjustment was needed. Architecture, page/SEO structure, tooling, image treatment, sitemap, robots and overall visual identity are unchanged in this pass. Unused controller originals remain untouched.

Validation performed after these changes:

- Both `python3 tools/check_site.py` and `python3 tools/check_site.py --publication` were rerun. Both exit 1 with exactly one reported failure: `verification limits missing`, caused by the hardcoded literal-word check described above. The checker was not modified, bypassed or reported as passing. All its other assertions reported no failures, including local targets, canonicals, sitemap and Product/Offer consistency.
- HTML Validate 11.16.0 passes both pages; sitemap XML and `git diff --check` pass. Comparing both HTML files with the pre-pass snapshot confirms the same tag/attribute structure, links and images except the requested homepage description text. JSON-LD is unchanged except its description/test-status values. CSS is byte-identical to the pre-pass snapshot; repository tooling, sitemap, robots and image assets match HEAD.
- Chrome checks pass at 320, 390, 768 and 1440 px: HTTP 200, no horizontal overflow or header crowding, exact requested copy, all images decoded, internal/photo links resolving, correct eBay handoff, skip links and full forward/reverse keyboard navigation. JavaScript-disabled homepage-to-product navigation and the eBay link pass.
- Disposable sold-state browser rehearsal passes: `Sold` / `SoldOut` agree, product URL returns HTTP 200, active purchase action and homepage item are removed, technical content and sitemap remain, and an unknown URL returns HTTP 404. The sold-copy publication checker reports the same single literal-word failure, not a clean pass. The repository remains in the available state.
- Fresh full-page screenshots at 1440 px desktop, 390 px mobile and 768 px tablet were visually inspected. `.qa/final-copy/` contains `homepage-desktop.png`, `homepage-mobile.png`, `product-desktop.png`, `product-mobile.png`, `homepage-tablet.png` and `product-tablet.png`. These are local ignored review artifacts, not deployed assets.
- Fresh mobile Lighthouse 13.5.0: both pages score **100/100/100/100** for performance/accessibility/best practices/SEO. Homepage LCP 1.2 s; product LCP 1.7 s; both CLS 0. Local results only; production-host checks remain a separate launch step.

Branch: `feat/catalogue-v1`; existing HEAD: `3d87627`. This copy pass and the earlier visual/positioning refinements remain uncommitted for final review. No push, merge, deployment or catalogue expansion performed.

## Historical finalisation validation — 24 September 2026 (`f737df7`)

Historical result for `f737df7`, before the approved logo tagline and “complete as offered” amendments. The previous refinements were committed/pushed as `7c24114`. The then-current remote standards (`7175aa6`) and approved logo (`1ab5184`) were incorporated before that pass.

Changes:

- Added the small homepage contextual eyebrow: “Direct catalogue — specialist equipment available from stock”. Kept the approved H1, global-availability intro, “Available equipment” heading and full brand descriptor unchanged.
- Added `sales@benchspec.com.au` as header/footer `mailto:` links on both pages and a quiet item-enquiry line immediately beneath the eBay action. Added the operator-approved footer identity “BenchSpec · Operated by PartsLab · ABN 14 525 874 055”. eBay remains the primary purchase route; no direct checkout or new warranty promise was introduced.
- Incorporated the operator-supplied `site/assets/benchspec-logo.svg` from remote commit `1ab5184`. Its original canvas clipped the tagline and bottom of the icon; only the viewBox bounds were expanded from `0 0 1080 360` to `0 0 1146 384` (plus an end-of-file newline). All supplied artwork, paths and text are unchanged. CSS renders it white at a restrained size on the existing navy header and restores the original colour for printing. `site/assets/favicon.svg` reuses the exact five supplied icon paths on a square canvas.
- Homepage/product short condition now reads “Used item in very clean physical condition. Visually inspected and verified complete.” This is the operator-approved wording, consistent with the latest guide. The detailed condition retains the explicit process-testing boundary, specific 120 V handling wording, known service-history limitation and separate-controller exclusion. No functional-test success, refurbishment or generic compatibility claim was added. Descriptive metadata and JSON-LD wording match the visible condition; Offer structure, price, availability and destination are unchanged.
- The existing validator now requires the explicit “Functional operation has not been tested under process conditions” statement, with case/whitespace normalisation. It no longer accepts a bare “untested” label. No check was disabled and no new tooling dependency was introduced.
- `CATALOGUE_GUIDE.md` already contains the approved short condition wording; it now also records use of the approved logo/derived favicon. README points maintainers to the guide. WORK.md distinguishes the current passing results from the historical literal-word failure.
- No new product, page architecture, framework, build step, application script, analytics, hosting or integration. Product URL, photography/treatment, canonical URLs, sitemap and robots remain unchanged. CSS adjustments are confined to the logo, eyebrow spacing, quiet contact/footer text and a 24 px minimum header-link target height; the latter fixes the touch-spacing issue exposed when the email link was added.

Final validation:

- `python3 tools/check_site.py` and `python3 tools/check_site.py --publication`: pass for both pages, including JSON-LD/visible identifiers, price, availability, destination, local assets, canonical URLs and sitemap consistency. HTML Validate 11.16.0 passes both pages; sitemap and both SVG files parse as XML; `git diff --check` passes.
- Verification-limit regression checks pass in normal and publication modes: approved wording and wrapped whitespace are accepted; deleting the visible limitation (even while retaining it in JSON-LD), using only “Untested”, using a vague non-verification statement, or claiming functional testing are all rejected. No weakening of the explicit disclosure requirement.
- Chrome checks pass at 320, 390, 768 and 1440 px: HTTP 200, no horizontal overflow or header crowding, exact approved copy, all images decoded, internal/full-size photo links resolved, and complete forward/reverse keyboard navigation with visible focus. JavaScript-disabled catalogue navigation and eBay handoff remain available.
- Logo and favicon return HTTP 200 with SVG content types and decode successfully. Comparison with the supplied SVG confirms unchanged artwork and identical favicon icon paths. All five email anchors use exactly `mailto:sales@benchspec.com.au`; keyboard access is verified. No email was sent and mailbox deliverability was not tested.
- Visible eBay action and structured Offer still point to `https://www.ebay.com.au/itm/198659547917`. Correct target consistency is verified locally; live offer/price/stock and destination-specific shipping remain a pre-launch recheck, as recorded above.
- Disposable sold-state rehearsal passes the publication validator and browser checks: `Sold` / `SoldOut` agree, buying instructions and purchase action are removed, homepage stock entry is removed, permanent product URL remains HTTP 200, technical content/photos/sitemap remain, and unknown paths return HTTP 404. The repository retains the available state.
- Review screenshots at 1440 px desktop and 390 px mobile are `.qa/finalisation/homepage-desktop.png`, `homepage-mobile.png`, `product-desktop.png` and `product-mobile.png`; both 768 px tablet captures are retained alongside them. These are ignored local review artifacts, outside the deployable site.
- Final desktop/mobile screenshots were visually inspected after the header touch-target adjustment. Fresh mobile Lighthouse 13.5.0 scores are **100/100/100/100** for performance/accessibility/best practices/SEO on both pages. Homepage LCP 1.5 s; product LCP 1.7 s; both CLS 0. These are local preview results, not production-host measurements.

That finalisation was committed and pushed as `f737df78170c3e541144c1b79ab45fc7cb92a82e`. Unused controller originals were left untracked and untouched. No merge to `main`, deployment or DNS changes were included.

## Historical approved-state validation — 24 September 2026

Reconciled against the latest approved remote revision `8d5c98a`. Its existing commits already supply the “SPECIFIED • VERIFIED” logo, “verified complete as offered” wording on both pages and in descriptive metadata/JSON-LD, and the matching catalogue guide. They were fast-forwarded locally and validated without further website, CSS, asset or tooling edits. The only new repository change in this pass is this reconciled work record.

Confirmed final state:

- Header uses `site/assets/benchspec-logo.svg` with the exact approved logo tagline; `site/assets/favicon.svg` remains the favicon. The longer live descriptor, homepage contextual eyebrow, H1, intro, “Available equipment” heading, public email and PartsLab/ABN footer identity retain their exact approved wording.
- Product short condition is exactly “Used item in very clean physical condition. Visually inspected and verified complete as offered.” The homepage, product meta/OG descriptions and JSON-LD description/test status consistently use “verified complete as offered”.
- Detailed verification and 120 V handling wording remain unchanged and exact. No prohibited primary label, generic compatibility disclaimer, speculative non-test disclaimer or functional-test success claim has been introduced. eBay remains the primary transaction route.
- Existing explicit process-testing-limit validation is unchanged. CSS, favicon, product photographs, sitemap, robots and validator are byte-identical to `f737df7`; architecture, page hierarchy and catalogue scope are unchanged.

Fresh validation results:

- `python3 tools/check_site.py`: **pass**. `python3 tools/check_site.py --publication`: **pass**. JSON-LD parses and agrees with visible identifiers, price, status and destination; canonical URLs and sitemap membership agree.
- HTML Validate 11.16.0: **pass** for both HTML pages. `xmllint --noout site/sitemap.xml site/assets/benchspec-logo.svg site/assets/favicon.svg`: **pass**. `git diff --check`: **pass**.
- Chrome checks at 1440 px desktop and 390 px mobile (also 320/768 px): **pass**. No horizontal overflow or header crowding. All images decode, local links resolve, exact text assertions pass, full forward/reverse keyboard navigation and skip links pass, and JavaScript-disabled product navigation remains functional.
- Logo/favicon: **pass**, HTTP 200 with SVG content types and successful decoding. SVG text is exactly “BenchSpec” / “SPECIFIED • VERIFIED”; measured artwork fits inside the viewBox without clipping. Desktop/mobile screenshots were visually inspected.
- All five `mailto:sales@benchspec.com.au` anchors have the correct address/text and are keyboard accessible. No email was sent or mailbox deliverability claimed. Visible and structured eBay destinations both remain `https://www.ebay.com.au/itm/198659547917`; the separate live-offer launch recheck remains outstanding.
- Sold-state rehearsal on a disposable copy: **pass**, including the publication checker, Sold/SoldOut agreement, removal from the homepage and removal of the purchase action, permanent URL HTTP 200, retained specifications/photos/sitemap, and unknown-route HTTP 404. Repository stock remains available.
- Fresh validator regression checks in both modes accept the approved process-testing statement and reject its removal, a bare “Untested” replacement or an opposite successful-test statement. The limitation left in JSON-LD alone does not satisfy the visible-content check.
- Updated screenshots: `.qa/approved-final-state/homepage-desktop.png`, `homepage-mobile.png`, `product-desktop.png` and `product-mobile.png`, with tablet captures alongside. These remain ignored local review artifacts outside `site/`. No new Lighthouse run was requested or performed for this confirmation pass; all earlier Lighthouse scores above are explicitly historical.

The containing validation-record commit is on `feat/catalogue-v1`; the final SHA and remote verification are reported in the handoff. Unused controller originals remain untracked and untouched. No merge, deployment or DNS changes. Remaining launch checks are unchanged under “Unresolved items”.

## TSI 4140D sold-state update — 7 October 2026

- Marked TSI 4140D / BS-TSI-001 as sold following operator confirmation. The permanent product page, technical record, photographs and sitemap entry remain in place.
- Changed structured availability to `SoldOut`, removed the active eBay purchase link and buying instructions, retained A$750 as the clearly labelled last asking price, and kept the former eBay URL only in the unavailable structured Offer as provenance.
- Moved the TSI card out of the available-equipment list into a separate sold-equipment catalogue section and reduced the available count to 10.

# Thomas 118ZC20/24UV pump + SK604530 controller page — 14 October 2026

- Added `/products/thomas-118zc20-24uv/` and the corresponding available-equipment card for the consolidated Thomas / Gardner Denver pump and controller assembly, BenchSpec reference `BS-THOM-001`, combined audit 31007.
- Product identity, condition and functional-test wording are grounded in the completed 12 October audit under `../bs-ops`: pump model / MPN `118ZC20/24UV`, 24 V DC / 4.5 A pump rating, trace `DT/SR0314 00000022`, supplied `SK604530` controller, controller board marking `ZETEX 5-7025 REV0` and sticker `48150-60C 20AMP`.
- The page records the completed paired test in natural buyer-facing language: the supplied controller operated this pump normally at 24 V DC, startup current was approximately 3 A and unloaded running current settled at approximately 1.5 A. In line with the repo-local catalogue skill, the positive scoped test statement defines the verification boundary without publishing the audit's routine unperformed-test line. No external power supply is included.
- Current commercial facts are A$449, one assembly available and live eBay item `198712188998`. The former controller record `BS-THOM-002` is not presented as a separate saleable item.
- All five buyer-facing actual-item photographs from the audit record were copied unchanged to `raw-images/thomas-118zc20-24uv/` and converted to full-resolution and 480 px WebP assets without retouching, cropping, generated imagery or substitute photography.
- Added page-scoped long-identifier wrapping and a two-column mobile gallery for the four supporting photographs. At a measured 390 px viewport, document and body widths remain 390 px with no overflowing elements; the full-page mobile capture and 1440 px desktop capture were visually reviewed.
- `python3 tools/check_site.py` and `python3 tools/check_site.py --publication` pass for all 15 HTML pages. The new route, lead image and responsive image return HTTP 200 from the local server, the sitemap and SVG assets parse with `xmllint`, and `git diff --check` passes.

## Thomas buyer-positioning revision — 14 October 2026

- Reworked the Thomas page and homepage entry around its buyer-relevant identity as a specialist OEM 24 V BLDC gas diaphragm pressure/vacuum pump for precision gas-handling, sampling and instrumentation systems. Exact `118ZC20/24UV` and `SK604530` identifiers remain prominent throughout.
- Added exact-model Thomas catalogue performance data referenced by the durable Ops record: 25.8 L/min pressure free flow, 26.6 L/min vacuum free flow, 1.4 bar continuous / 2.1 bar intermittent maximum pressure and approximately −810 mbar maximum vacuum. These values are clearly labelled as manufacturer data and are not represented as BenchSpec measurements.
- Rebuilt the visible description, SEO metadata and Product JSON-LD together. BenchSpec's completed functional check remains separate and affirmative: pump and supplied controller tested together at 24 V DC and operating normally, with approximately 3 A startup and 1.5 A unloaded running current.
- Recovered the five edited sale photographs from the live eBay listing data after the Ops working copies had reverted. Restored that exact gallery to the Ops audit record, regenerated the catalogue WebP assets from the recovered full-resolution files, and updated intrinsic dimensions for the new crops.

# Perma Pure FC125-240-5MP price update — 15 October 2026

- Revised the public asking price from A$795 to A$745 per unit by operator direction.
- Kept quantity, availability, eBay item `198644525062`, photographs, condition wording and verification boundary unchanged.
- Updated the homepage card, visible product offer, descriptive metadata, Product structured data and sitemap review date together.

# Allen-Bradley 1783-BMS20CL Stratix 5700 page — 14 October 2026

- Added `/products/allen-bradley-1783-bms20cl/` and the corresponding available-equipment card for the individually audited Unit 1 switch, serial `FDO2713JDL4`, SKU `BS-AB-1783-BMS20CL`.
- Grounded identity, configuration, condition and test claims in Ops audit `5025-3037070`: Series A, 2023 manufacture, LANLITE software, fitted power/alarm terminal blocks, normal startup, successful Device Manager access, all 18 RJ45 copper interfaces passing link/data testing, and factory reset after testing. The SFP interfaces are specifically identified as outside the completed test scope.
- Published the current A$495 asking price and live eBay destination `198714140303` consistently across visible copy and Product structured data.
- Copied the four approved Unit 1 actual-item images unchanged into `raw-images/allen-bradley-1783-bms20cl/` and generated full-resolution and 480 px WebP catalogue assets.

## Allen-Bradley 1783-BMS20CL quantity update — 17 October 2026

- Revised public availability from one to three units by operator direction, sold individually at A$495 each.
- Updated the homepage card, visible product offer, meta/OG descriptions and Product Offer inventory level together. Kept the serial-specific photographs, condition and completed test record explicitly scoped to the audited 2023 unit shown.

# Swagelok KPR1DRF412A20000 pressure regulator page — 17 October 2026

- Added `/products/swagelok-kpr1drf412a20000/` and an available-equipment card for the Swagelok KPR Series pressure-reducing regulator, audit 13023 / SKU `BS-SWAG-004`.
- Positioned the item for instrumentation and process pressure-control searches while retaining the exact `KPR1DRF412A20000` identifier prominently. Published current manufacturer exact-part data including 316 stainless construction, 0–25 psig outlet range, 3600 psig maximum inlet, 1/4 in female NPT ports and 0.06 Cv.
- Described the unused-surplus condition and preserved unopened packaging positively, with the specific verification boundary recorded naturally. Published A$449 and eBay item `198721206357` consistently in visible copy and Product structured data.
- Copied both approved actual-item photographs unchanged from the canonical Ops audit record and generated full-resolution and 480 px WebP catalogue assets.
- Reviewed the complete page at 1440 px desktop and 390 px mobile. Added page-scoped long-identifier wrapping after the initial mobile review; the corrected page measures 390 px viewport and 390 px document width with no overflowing elements. Both catalogue validators, publication mode, XML parsing and diff checks pass.

# Domel 497.3.230 EC blower + 497.2.358-3 controller page — 17 October 2026

- Added `/products/domel-497-3-230/` and an available-equipment card for the consolidated Domel blower/controller assembly, audit 13015 / SKU `BS-DOME-001`.
- Positioned the assembly as a 230 V brushless EC radial blower for industrial airflow, vacuum and process-air applications while retaining exact blower `497.3.230` and controller `497.2.358-3 v.G` identifiers.
- Published the A$549 asking price and eBay item `198721243497`. Manufacturer data is clearly identified: 1100 W, 64.7 L/s maximum airflow, 23.4 kPa sealed vacuum, 135 mm diameter and 1.2 kg blower mass.
- Described BenchSpec's completed check naturally: the supplied blower and controller were briefly operated together from 230 V AC; the blower started immediately and produced substantial airflow. The specific open-PCB electrical-safety boundary is retained without expanding into speculative warnings.
- Copied the five actual-item images present in the canonical Ops folder unchanged and generated full-resolution and 480 px WebP assets. The sixth audit-reserved filename was not present and is not represented on the site.
- Reviewed the complete page and catalogue card at 1440 px desktop and 390 px mobile. The mobile document and viewport both measure 390 px with no overflowing elements; image order, identifier wrapping, offer prominence and technical-table readability are clean.

## Allen-Bradley 1783-BMS10CL sold-state update — 12 December 2026

- Marked the single 1783-BMS10CL Series A switch sold following Craig's confirmation. Evidence reviewed: durable Ops batch audit and listing-bms10cl.md under lots/grays-3037070-lot-5025/items/5025-3037070-stratix-5700-batch/; live public catalogue confirmed the retained A$249 asking price. The older Ops proposed price is not used as current commercial evidence. No sale price, sale date or new testing is inferred.
- Moved its homepage card to Sold equipment; counts are now 30 available listings and 3 retained sold records. Retained the permanent product URL, technical/condition record and actual-item photographs.
- Updated visible status, SEO/social descriptions and Product Offer to Sold/SoldOut with inventory zero; removed the purchase action, buying instructions and item-specific shipping readiness. A$249 is explicitly labelled Last asking price. The former eBay destination remains only in the unavailable structured Offer as provenance.
- Updated the catalogue review date and regenerated the sitemap while preserving the product URL. Both catalogue checks, including publication mode, and git diff --check pass for all 34 HTML pages.
- Desktop (1440 px) and mobile (390 px) browser checks pass: no overflow, Sold/SoldOut agreement, zero purchase/eBay anchors on the product page, correct homepage section/counts, permanent URL HTTP 200 and unknown URL HTTP 404. Product and sold-card screenshots were visually reviewed; review artifacts and the temporary evidence map are ignored under .qa/1783-bms10cl-sold/.
