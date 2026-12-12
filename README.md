# Ouralus open data

Five datasets about the US research peptide market, published as files so they
can be cited and checked rather than retyped. Each one is generated from the
same records the human-readable page renders, so a file and its page cannot
disagree. Every figure carries the date it was read.

Maintained by [Ouralus](https://ouralus.com), a US supplier of research
peptides. **We sell in this market**, so read the disclosure on each dataset
below. Nothing here is scored, ranked or recommended, and our own row is
labelled wherever we appear in one.

Licence: CC BY 4.0. Attribute Ouralus and link the source page.

Permanent, citable copy: Zenodo, DOI [10.5281/zenodo.25030221](https://doi.org/10.5281/zenodo.25030221).

## 1. Published dose records

`data/peptide-doses.csv` · `data/peptide-doses.json`

Every amount a published study gave, across 15 research peptides. Each record
was read from the cited study's own PubMed abstract and keeps that study's
units. Nothing is recalled, converted between units, or scaled between species.

A record with an **empty `pmid` states an absence** — a compound no published
study has ever given to a person — rather than a missing value. That is the
most useful thing in the file. Five compounds we sell have no published human
amount at all.

Columns: `compound`, `species`, `route`, `amount`, `context`, `year`, `pmid`,
`pubmed_url`, `source_page`.

Source: <https://ouralus.com/research/guides/peptide-dose-database/>

## 2. What US stores state about shipping, lost parcels, refunds and payment

`data/store-policies.csv` · `data/store-policies.json`

One record per US research peptide store, each cell read off that store's own
public pages on the date in the record. No score, no rating, no adjective about
any store.

An **empty cell means those pages did not state it** — never that the store
refuses. One store publishes nothing at all about a parcel that never arrives;
another covers a lost parcel only if you paid extra for insurance. Those are
findings, not gaps, and they are why the empty cells are left empty.

Columns: `store`, `payment_methods_listed`, `same_day_cutoff`, `lost_parcel`,
`damaged_parcel`, `refunds_and_returns`, `free_shipping`, `ships_to`,
`support`, `is_ouralus`, `sources`, `source_pages_read`, `page`.

**Disclosure:** the record with `is_ouralus=yes` is our own published terms. It
is included so the comparison is readable rather than hidden.

Source: <https://ouralus.com/research/guides/peptide-store-policies-compared/>

## 3. What the market charges, by compound and vial size

`data/peptide-market-prices.csv` · `data/peptide-market-prices.json`

The lowest and middle listed offer for every vial size of 11 compounds, with
how many offers each figure counts.

Offer prices and offer counts are **copied** from a public price tracker on the
read date. The two per-mg columns are **computed** from them, because dividing a
price by a vial size is arithmetic rather than a claim. `read_date` differs per
compound on purpose: it is the date on the copy actually read, and it is never
rounded forward.

The finding worth knowing before you use it: vial size moves price per mg
further than the choice of store does.

**No store is named in this file, by design.**

Columns: `compound`, `vial_mg`, `offers_counted`, `lowest_offer_usd`,
`median_offer_usd`, `lowest_usd_per_mg`, `median_usd_per_mg`, `stores_tracked`,
`read_date`, `source_label`, `source_url`.

Source: <https://ouralus.com/research/guides/peptide-prices-per-mg/>

## 4. FDA category 2 bulk substances, and the withdrawn nominations

`data/fda-compounding.csv` · `data/fda-compounding.json`

Both tables from FDA's bulk-substances page: the substances in category 2 of
the interim policies with the list and date each was added, and the substances
previously in category 2 whose nominations were withdrawn.

**Scope, and it matters.** These lists are about what a compounding pharmacy may
compound under sections 503A and 503B of the FD&C Act. They are not a
controlled-substances schedule, they say nothing about possession, and they say
nothing about material sold for laboratory research. A substance that is not in
category 2 is **not** thereby allowed, safe or legal.

The most repeated claim in this category is that FDA banned BPC-157. That is
not what the page says: BPC-157 is in the withdrawn table, previously in
category 2 and withdrawn by its nominator.

The `concern` column is **our abridgement**, not an FDA quotation. The source
URL carries the full text.

Columns: `substance`, `status`, `compounding_list`, `date_added`,
`concern_abridged_by_ouralus`, `sold_by_ouralus`, `fda_source_url`,
`fda_content_current_as_of`, `read_date`.

Source: <https://ouralus.com/research/guides/fda-compounding-list-peptides/>

## 5. Measured vial content against label

`data/ouralus-label-accuracy.csv`

Janoshik's measured quantity per vial against the label for 21 vials of 21 different products or sizes: 16 over label, 5 under, none exact, median difference 7%. One vial per row, one analysis date per row, and the lab verify key on every row, so each report can be pulled from janoshik.com/verify. **Not a specification or a batch average**: there are no lot numbers on these reports, and the reports were ordered by the manufacturer of the stock Ouralus sells, not by Ouralus. Two bacteriostatic water rows are marked `excluded=yes` because that report gives a concentration, not a quantity per vial.

Source: <https://ouralus.com/research/guides/peptide-vial-content-vs-label/>

## Corrections

If a cell is wrong, say so and it gets changed: <support@ouralus.com>. A store
that wants its own row re-read can ask and we will re-read it.

## How these files are made

Generated by the site that publishes them, from TypeScript records under
`src/data/`, and served at `/research/data/`. This repository is a mirror,
refreshed by `scripts/open-data-repo.sh` in the site repository. The live files
are always the newest:

- <https://ouralus.com/research/data/peptide-doses.json>
- <https://ouralus.com/research/data/store-policies.json>
- <https://ouralus.com/research/data/peptide-market-prices.json>
- <https://ouralus.com/research/data/fda-compounding.json>

Machine-readable index of everything published here:
<https://ouralus.com/llms.txt>
