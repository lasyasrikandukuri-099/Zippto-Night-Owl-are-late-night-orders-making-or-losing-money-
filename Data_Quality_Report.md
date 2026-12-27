# Data Quality Report

## Reconciliation

| Check | Rows | Treatment |
|---|---:|---|
| Raw rows | 340,249 | Input orders file |
| Duplicate rows removed | 3,702 | One row per `order_id`; prefer app record when paired |
| Unique order IDs after dedupe | 336,547 | Deduplicated transaction/refund records |
| UTC-stamped rows | 102,224 | Convert `Z` timestamps from UTC to IST |
| Rows requiring city normalization | 102,359 | Trim/case normalize and map aliases to four canonical cities |
| Raw test rows | 917 | Exclude from analytical population |
| Test rows after dedupe | 900 | 870 delivered, 30 cancelled |
| Refund rows after dedupe | 10,005 | Negative GMV, linked to base order ID; not counted as delivered orders |
| Cancelled rows after dedupe | 8,691 | Exclude |
| Delivered rows after dedupe | 317,851 | Before test-order exclusion |
| Final clean delivered orders | **316,981** | Delivered, non-test, deduplicated, canonical city, valid IST timestamp |

## City normalization

| Raw spelling | Rows | Canonical city |
|---|---:|---|
| Bombay | 15,687 | Mumbai |
| mumbai | 15,577 | Mumbai |
| bengaluru + trailing space | 11,624 | Bengaluru |
| Bangalore | 11,578 | Bengaluru |
| BLR | 11,501 | Bengaluru |
| Gurgaon | 9,228 | Gurugram |
| gurugram | 9,088 | Gurugram |
| hyderabad + trailing space | 9,041 | Hyderabad |
| Hyd | 9,035 | Hyderabad |

There were no unrecognized city values after mapping.

## Timestamp handling

The raw file has 102,224 `created_at` values ending in `Z` (UTC). These were parsed as timezone-aware UTC and converted to `Asia/Kolkata`. The remaining naive timestamps were interpreted as IST. The conversion is applied before deriving the hour and the night flag.

## Refund handling

Refund rows have `status='REFUNDED'`, negative GMV, and a `-R` suffix on `order_id`. After deduplication, all 10,005 refund records matched a base order. Refund GMV is linked to the original delivered order and used for net GMV, net revenue, and refund rate. Refund rows are not included as delivered orders.
