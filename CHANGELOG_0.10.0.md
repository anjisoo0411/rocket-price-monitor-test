# 0.10.0

- Added an on-screen seller-center file upload for SmartStore, eBay, 11st, and Ohouse.
- Added legacy `.xls` parsing for authorized 11st exports, including the specified column E product number.
- Added Ohouse XLSX/CSV parsing using column F product number and `옵션판매가`; product links use the Ohouse goods URL pattern.
- De-duplicated repeated option rows by listing URL when showing seller candidates.
- Existing product master and stored database records are not replaced or migrated destructively. This source package is not deployed.