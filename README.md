# 180.se Missed Call Shortcut

This public repo signs an Apple Shortcut with GitHub Actions on a macOS runner.

Shortcut behavior:

1. Ask for a missed-call number.
2. Convert `+` to `00`.
3. Remove everything except digits.
4. Open `https://www.180.se/nummer/<cleaned-number>`.

The signed `.shortcut` file is attached to each workflow run as an artifact named `signed-shortcut`.

