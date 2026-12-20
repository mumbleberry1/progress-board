# progress-board

A progress board page for checking work status from a phone or laptop browser. Published with GitHub Pages.

## How to view

1. Open the published address in a browser.
2. Enter the password and press "열기" (Open).
3. Tick "이 기기에서 기억" (Remember on this device) to open it directly next time on that device. Do not tick it on shared devices.

The opened board refreshes every 20 seconds and picks up newly published content.

## Files

`index.html` (lock screen and encrypted board), `robots.txt` (asks search engines not to index), `.nojekyll`.

## Security

- Board content is committed only in encrypted form (PBKDF2-SHA256 key derivation, AES-256-GCM).
- Decryption happens only inside the visitor's browser. The password and plaintext are never sent anywhere.
- The repository is public, so anyone can download the ciphertext. What protects the content is the length and unpredictability of the password.
- No passwords, account details or source data are stored in this repository.

## Updates

The source board is maintained outside this repository. When it changes, it is re-encrypted and `index.html` is replaced. Each publish uses fresh random values, so the ciphertext changes every time.

## Notes

- If the password is lost, the page cannot be opened, and it cannot be recovered from this repository.
- After a password change, devices that remembered the old one must enter the new one.
