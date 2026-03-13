# Windows Codex Sandbox `apply_patch` Failure

## What This Report Covers

- native Windows
- a real Codex session
- Codex internal `apply_patch`
- a workspace root that is already meant to be writable by the sandbox identity

This report does not cover:

- WSL
- plain NTFS access denied errors
- `.git` or other paths that were intentionally blocked with `Deny` rules
- file writes done by shell commands instead of `apply_patch`

## Exact Error Text

Typical error text:

```text
Failed to apply patch
execution error: Io(Custom { kind: Other, error: "windows sandbox: setup refresh failed with status exit code: 1" })
```

The key text is:

```text
windows sandbox: setup refresh failed with status exit code: 1
```

## This Run Counts Only If

- Codex uses its internal `apply_patch` path
- the session output shows `apply_patch`
- Codex does not switch to `shell_command`, PowerShell, Node.js, Python, or any other non-`apply_patch` write path

If Codex uses any write path other than `apply_patch`, stop. That run does not count.

## Observed Pattern

The pattern that matters is:

1. `apply_patch` works at the workspace root.
2. `apply_patch` works in an already healthy direct child of the workspace root.
3. `apply_patch` can create a brand-new direct child of the workspace root once.
4. A later `apply_patch` into that same direct child can fail.
5. A nested path under an already healthy direct child can still work.

Short version:

- this looks path-shape sensitive
- this does not look like a simple "cannot write this file" failure

## Why This Is Easy To Misread

Raw filesystem checks can still pass.

Examples:

- `whoami`
- `whoami /groups`
- `Get-Acl`
- `icacls`
- a PowerShell temp-file write
- a Node.js temp-file write

Those checks prove filesystem access.

They do not prove that Codex's internal Windows sandbox refresh succeeds for `apply_patch`.

## ACL Context That Matters

Check these paths:

1. every parent directory from the drive root down to the workspace root
2. the workspace root
3. one known-good direct child
4. one failing direct child

The exact names will differ on every machine.

What matters is the access pattern.

### Parent Chain Above The Workspace Root

Every parent directory above the workspace root must allow the sandbox identity to reach the workspace root.

This often comes from broad inherited entries such as:

- `Administrators`
- `SYSTEM`
- `Users`
- `Authenticated Users`

Do not copy this example exactly.

Compare only the access pattern.

Example ACL shape only:

```text
C:\work
  BUILTIN\Administrators:(I)(OI)(CI)(F)
  NT AUTHORITY\SYSTEM:(I)(OI)(CI)(F)
  BUILTIN\Users:(I)(OI)(CI)(RX)
  NT AUTHORITY\Authenticated Users:(I)(M)
  NT AUTHORITY\Authenticated Users:(I)(OI)(CI)(IO)(M)
```

Notes:

- built-in names may be localized
- compare rights, not display language
- if traversal is blocked anywhere above the workspace root, this is a different problem

### Workspace Root ACL Shape

The workspace root must allow the sandbox identity to create and modify direct children.

Do not copy this example exactly.

Compare only the access pattern.

Example ACL shape only:

```text
C:\work\example-repo
  <MACHINE>\CodexSandboxUsers:(OI)(CI)(M)
  <MACHINE>\CodexSandboxOffline:(OI)(CI)(M)
  BUILTIN\Administrators:(I)(OI)(CI)(F)
  NT AUTHORITY\SYSTEM:(I)(OI)(CI)(F)
  BUILTIN\Users:(I)(OI)(CI)(RX)
  NT AUTHORITY\Authenticated Users:(I)(M)
  NT AUTHORITY\Authenticated Users:(I)(OI)(CI)(IO)(M)
```

The exact text may vary.

The key points are:

- the sandbox identity has effective `Modify` at the workspace root
- those rights can flow to child files and child directories

## What To Capture

Capture:

- Codex version
- exact error text
- proof that Codex used `apply_patch`
- whether the failure happened on the second patch into the same direct child
- whether nested patches under a known-good direct child still worked
- `icacls` output for:
  - at least one parent above the workspace root
  - the workspace root
  - a known-good direct child
  - a failing direct child
