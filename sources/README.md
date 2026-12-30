# Derived data

This file describes the columns of [`fbi-vault-parts.csv`](fbi-vault-parts.csv).

| Column | Meaning |
|---|---|
| `part` | FBI Vault part number (01–123), as listed on <https://vault.fbi.gov/D-B-Cooper%20>. |
| `vault_bytes` | PDF size in bytes as displayed on the Vault part view page (read 2026-12-29). |
| `vault_pages` | Page count. Parts 01–07: counted from the downloaded Vault PDFs. Parts 08–123: leaf count from the Internet Archive component whose byte size matches the Vault part exactly. |
| `vault_url` | Vault view page URL. |
| `mirror_files` | Internet Archive (`D.B.Cooper`) PDF filenames matched by exact byte size; blank for Parts 01–07 (no match). |
| `mirror_pages` | Leaf count of the matched mirror component. |
| `note` | What is special about the row (duplicates, legacy naming, opening-part content). |

Built from sources [S001–S003](../SOURCES.md). It is a finding aid: if the Vault's files change, re-measure before relying on a row.
