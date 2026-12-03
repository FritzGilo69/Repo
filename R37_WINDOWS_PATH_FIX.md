# Windows absolute-path regression fix

The preview safe-module resolver now explicitly recognizes drive-letter absolute paths such as `C:\\Windows\\...` even when running on Linux. The preview smoke test mirrors the production guard.
