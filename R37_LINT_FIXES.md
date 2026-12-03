# r37 lint fixes

The verification workflow now applies two lint corrections before checks: an inline `no-control-regex` suppression on the Windows-invalid filename character guard, and `const` for the immutable fixed-gap counter.
