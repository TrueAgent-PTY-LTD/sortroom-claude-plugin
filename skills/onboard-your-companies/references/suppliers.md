# Suppliers

1. The mapping table tells SortRoom which supplier and codes go with what it reads. `list_mappings` shows it. An import from a spreadsheet is a file upload on the Mappings page (screen step, page `mappings`). Rows can also be added one at a time with `save_mapping`.
2. Ask for the five to ten suppliers they pay most often. For each, `list_suppliers` to find it, then offer:
   - payment terms with `get_supplier_terms` and `set_supplier_terms` (days after the invoice date, or end of month), only where Xero or QuickBooks does not already hold them;
   - coding defaults with `get_supplier_coding_defaults` and `set_supplier_coding_defaults`, if the business uses coding lists.
3. Due dates for suppliers with no terms: `get_due_date_settings`, and `set_due_date_settings` if the admin wants a different default.

Do not try to set up every supplier. SortRoom learns from each approved invoice.
