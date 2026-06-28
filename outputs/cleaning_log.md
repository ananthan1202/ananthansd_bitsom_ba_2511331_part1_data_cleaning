# Issues Found

- Missing region values: 25
- Missing ship mode values: 21
- Missing discount values: 18
- Exact duplicate rows: 20
- Duplicate order IDs with conflicting information: 24
- Negative discounts: 15
- Discounts above 50%: 8
- Ship dates earlier than order dates: 91

# Cleaning Actions Performed

- Preserved raw dataset separately.
- Standardized text fields using trimming and formatting.
- Standardized date formats.
- Filled missing region values with "Unknown".
- Filled missing ship mode values with "Unknown".
- Replaced missing discounts with 0 where applicable.
- Removed 20 exact duplicate records.
- Retained and flagged conflicting duplicate order IDs.
- Created calculated fields for sales, profit, profit margin, shipping delay, month, and year.

# Business Rules Applied

- Missing region → Filled with "Unknown".
- Missing ship mode → Filled with "Unknown".
- Missing discount → Treated as 0.
- Negative discounts → Flagged as invalid.
- Discounts above 50% → Flagged as invalid.
- Ship date before order date → Flagged as invalid.
- Cancelled orders excluded from completed sales reporting.
- Failed payments excluded from completed sales reporting.
- Refunded orders summarized separately.

## Records Removed

- 20 exact duplicate records removed.

##Records Flagged

- 24 duplicate order ID records flagged for review.
- 91 invalid shipping records flagged.
- 23 invalid discount records flagged.

## Assumptions

- Maximum valid discount assumed to be 50%.
- Missing discounts treated as 0 when other sales fields were available.
- Original raw data was preserved without modification.

## Limitations

- Conflicting duplicate order IDs require business review.
- Source-system errors cannot be automatically corrected.
