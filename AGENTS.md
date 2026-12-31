This is a Blood package (`package.blood` + `.blood` files).
Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood guide list` for all topics.
Run `blood check`, `blood test`, and `blood lint` after edits.

- `filefetti.blood` is pure planning and formatting; keep filesystem calls out of it.
- `generate.blood` owns filesystem writes and the manifest format.
- `main.blood` owns CLI parsing and user-facing messages.
- Seeded output and the manifest layout are documented in `README.md`; update tests and docs together if either changes.
