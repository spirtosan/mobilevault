# Mobile Vault (Android)

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-support-yellow.svg?logo=buy-me-a-coffee)](https://buymeacoffee.com/spirtosan)

An Android password vault based on **Shu PassVault** (desktop). It keeps the same strong offline encryption and adds protection against **losing** data: versioned, zero-knowledge remote backups to your own Ubuntu server, a master password hint and reminders, a recovery key for a forgotten master password, and local snapshot history.

> **Please note:** Mobile Vault is a personal project, built together with AI. Its encryption and
> security have **not been reviewed by a security expert**. Use it at your own risk, and always keep
> your Emergency Kit and a backup copy of your vault.

**Download:** the Android app is on the [Releases page](https://github.com/spirtosan/mobilevault/releases).
The backup server is optional; without it the vault works fully offline.

## Screenshots
Debug build with test data (no real vault).

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/task13-welcome.png" width="200" alt="Welcome screen"><br>Welcome</td>
    <td align="center"><img src="docs/screenshots/task06/08-unlock.png" width="200" alt="Unlock screen"><br>Unlock</td>
    <td align="center"><img src="docs/screenshots/task10/03-list-all.png" width="200" alt="Entry list with sections"><br>Entries and sections</td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/task06/05-entry-detail.png" width="200" alt="Entry details"><br>Entry details</td>
    <td align="center"><img src="docs/screenshots/task06/06-edit-generator.png" width="200" alt="Password generator"><br>Password generator</td>
    <td align="center"><img src="docs/screenshots/task06/03-emergency-kit.png" width="200" alt="Emergency Kit with recovery key"><br>Emergency Kit</td>
  </tr>
</table>

More screenshots, by task: [`docs/screenshots/`](docs/screenshots/).

## Folder contents
| Path | What |
|---|---|
| `docs/DESKTOP_APP_ANALYSIS.md` | How the desktop app works, the exact PVAULT1 file format, and weaknesses to fix |
| `docs/ANDROID_APP_SPEC.md` | Tech stack, features, security hardening, screens, milestones |
| `docs/VAULT_FORMAT_V2.md` | New file format: envelope encryption, recovery key, authenticated header, entry IDs |
| `docs/BACKUP_AND_RECOVERY.md` | Backup design: own-server HTTPS append-only API, retention, restore, conflicts, Emergency Kit |
| `android/` | Android project. `core-crypto` (M1, done): vault encryption library + tests; `tools/pvault2.py` Python reference |
| `server/` | Backup server (append-only HTTPS API), deploy files, smoke test |
| `reference/desktop-passvault/` | Copy of the desktop source, README, licence and screenshots (for UI reference) |
| `assets/` | App icon (`icon.png` 1.3 MB source and `icon.ico`); generate Android adaptive icons from `icon.png` |
| `test-vectors/` | Sample desktop-format vault + expected plaintext for unit tests |
| `tools/make_pvault1_sample.py` | Regenerates the sample vault (needs `pip install cryptography`) |

Licence: GPL-3.0 (inherited from the desktop app).

## Support the Project

If Mobile Vault is useful to you, consider buying me a coffee:

[![Buy Me a Coffee](https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20coffee&emoji=&slug=spirtosan&button_colour=FFDD00&font_colour=000000&font_family=Cookie&outline_colour=000000&coffee_colour=ffffff)](https://buymeacoffee.com/spirtosan)
