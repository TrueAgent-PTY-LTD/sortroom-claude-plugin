# Companies

A company is a legal entity that receives invoices. Its name, ABN, address and trading names are how each invoice finds its company.

1. `list_companies` and `list_adoptable_companies`. An organisation with no company yet can become one: `adopt_companies` with create, or use an existing company. Confirm each with the admin.
2. A company with no organisation: `bind_company` to the right one.
3. Ask the admin for any trading names or store codes suppliers print on invoices, and add them with `add_company_alias`.
4. Several companies at once from a spreadsheet: `import_companies` with the CSV text, preview first, then confirm.
5. Check with `get_setup_checklist` that **Companies** is done.
