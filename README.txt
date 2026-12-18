ARJUN GROUP - Admin Password Lock

1. Upload index.html to the root of your GitHub repository, replacing the old index.html.
2. Commit the change and open your GitHub Pages URL.
3. On first open, create an Admin Password (minimum 8 characters) and confirm it.
4. On later opens, enter the same password. Use the Lock button in the header to lock the screen.

IMPORTANT:
- This is a basic browser-side lock for casual access only. It is NOT secure server authentication.
- Anyone with technical access to the HTML/browser storage can bypass a client-side lock.
- Existing accounting data keys (ag_entries, ag_parties, ag_collections, ag_vouchers, ag_receipts) are preserved; this update does not clear them.
- Before replacing your current file, download the existing JSON backup from Backup / Restore and keep it safely.
- The password is stored as a salted PBKDF2 hash in this browser's local storage, not as plain text.
- The same browser/device retains its own local data. This does not synchronize data between devices.
