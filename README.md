# Whop seller fees (dated snapshots, latest 8 December 2026)

A small, dated table of the seller fees Whop publishes on its official fees page (https://docs.whop.com/fees), copied by hand. Snapshots so far: 27 October 2026 (`whop-fees-2026-10-27.csv`) and 8 December 2026 (`whop-fees-2026-12-08.csv`). It is meant for creators comparing what they keep from a sale, and for anyone tracking how Whop's pricing changes over time. Each new snapshot is added as a new dated file; old files are never edited.

## What changed between snapshots
Between 27 October and 8 December 2026 the headline rates did not move: card processing is still 2.7% + $0.30. The December page lists more lines than October's: ACH returned payments ($10) and ACH disputes ($25), SEPA Direct Debit returns (EUR 7.50) and disputes (EUR 20), early dispute alerts now named for both RDR and Ethoca, and the tax fee split into two rows (0.5% when you remit the tax yourself, 2% when Whop remits it). The page lists no separate platform fee.

## Columns
- `category`: Whop's own grouping (Payments, Payouts, Fraud and security, Revenue optimization)
- `fee`: the fee as Whop names it
- `percent`: percentage of the transaction or payout (blank if not published as one rate)
- `fixed_usd`: fixed amount in US dollars
- `charged_per`: what the fee is charged on
- `condition`: when it applies
- `source_url`, `checked_on`: where and when the row was read

## Notes
- Whop states this pricing applies to new merchants signing up today; enterprise pricing differs.
- Whop also mentions a platform fee on some sales but publishes no rate, so it is not in the table.
- Example: a $100 domestic card sale with every optional add-on on and tax collected costs 6% + $0.30 in fees (Whop's own worked example).

## Free calculator
The same figures power the free Whop fee calculator at https://promodrop.codes/tools/whop-fee-calculator and are described at https://promodrop.codes/data

## Licence
CC BY 4.0. Credit: Promo Drop, https://promodrop.codes

## DOI
Archived on Zenodo: https://doi.org/10.5281/zenodo.23693447
