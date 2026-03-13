# Fix Or Mitigate The Issue

## What This Is

- a targeted mitigation
- not proof of root cause

This mitigation is based on one repeated pattern:

- direct children of the workspace root are more reliable when they have explicit sandbox `Modify` entries
- inherited `Modify` alone may not be enough for Codex's internal sandbox refresh path

## Check The Same Issue Shape First

Do this before changing ACLs:

- confirm the error text matches
- confirm Codex used `apply_patch`
- confirm the workspace root is already writable by the sandbox identity
- confirm the full parent chain above the workspace root allows traversal

Use:

```powershell
$Workspace = 'C:\work\example-repo'
$FailingChild = 'C:\work\example-repo\fresh-patch-dir-01'

whoami
whoami /groups
$Path = (Resolve-Path $Workspace).Path
while ($true) {
  icacls $Path
  $Parent = Split-Path -Path $Path -Parent
  if ([string]::IsNullOrWhiteSpace($Parent) -or $Parent -eq $Path) { break }
  $Path = $Parent
}
icacls $FailingChild
```

Stop if:

- traversal is blocked anywhere above the workspace root
- Codex did not use `apply_patch`

That means you are fixing a different problem.

## Find The Sandbox Principal Names

Use the exact identity strings from your own machine.

Do not assume the names are exactly `CodexSandboxOffline` and `CodexSandboxUsers`.

Use:

```powershell
$Workspace = 'C:\work\example-repo'
(Get-Acl $Workspace).Access |
  Select-Object -ExpandProperty IdentityReference |
  Sort-Object -Unique
```

Common examples look like:

- `<MACHINE>\CodexSandboxOffline`
- `<MACHINE>\CodexSandboxUsers`

Your machine may differ.

## Minimal Fix For One Failing Direct Child

### One-Principal Example

Use this if your workspace ACL shows only one relevant sandbox principal:

```powershell
$FailingChild = 'C:\work\example-repo\fresh-patch-dir-01'
$SandboxPrincipal = '<MACHINE>\CodexSandboxOffline'

icacls $FailingChild /grant:r "$($SandboxPrincipal):(OI)(CI)M" /C
```

### Two-Principal Example

Use this if your workspace ACL shows both a sandbox user and a sandbox group:

```powershell
$FailingChild = 'C:\work\example-repo\fresh-patch-dir-01'
$SandboxUser = '<MACHINE>\CodexSandboxOffline'
$SandboxGroup = '<MACHINE>\CodexSandboxUsers'

icacls $FailingChild /grant:r "$($SandboxUser):(OI)(CI)M" "$($SandboxGroup):(OI)(CI)M" /C
```

What `grant:r` does here:

- replaces only the explicit grant for that principal
- keeps other users' entries in place
- makes the grant inheritable to child files and child directories

## Broader Fix For Immediate Children

Use this only if more than one top-level child has the same problem.

### One-Principal Example

```powershell
$Workspace = 'C:\work\example-repo'
$SandboxPrincipal = '<MACHINE>\CodexSandboxOffline'
$Excluded = @('.git', 'node_modules')

Get-ChildItem $Workspace -Force -Directory |
  Where-Object { $Excluded -notcontains $_.Name } |
  ForEach-Object {
    icacls $_.FullName /grant:r "$($SandboxPrincipal):(OI)(CI)M" /C
  }
```

### Two-Principal Example

```powershell
$Workspace = 'C:\work\example-repo'
$SandboxUser = '<MACHINE>\CodexSandboxOffline'
$SandboxGroup = '<MACHINE>\CodexSandboxUsers'
$Excluded = @('.git', 'node_modules')

Get-ChildItem $Workspace -Force -Directory |
  Where-Object { $Excluded -notcontains $_.Name } |
  ForEach-Object {
    icacls $_.FullName /grant:r "$($SandboxUser):(OI)(CI)M" "$($SandboxGroup):(OI)(CI)M" /C
  }
```

Keep `.git` and other intentionally protected children excluded unless you explicitly want to change them.

## Do Not Use These Shortcuts

Do not use:

- `icacls /reset`
- `icacls /inheritance:r`
- blanket ACL rewrites on the whole drive
- blanket ACL rewrites on every parent directory
- removal of unrelated users' ACEs

Those actions are too broad.

They can hide the bug.

## Optional Scripted Repair

If you already have a purpose-built repair script, it should:

- inspect the workspace ACL first
- use the exact sandbox principal names from that machine
- target direct children only
- exclude protected children such as `.git`
- avoid rewriting unrelated users

If the script cannot auto-discover the names, pass them explicitly.

## What The Mitigation Should Change

After the mitigation, the failing direct child should show explicit sandbox allow entries.

Do not copy this example exactly.

Compare only the access pattern.

Example ACL shape only:

```text
C:\work\example-repo\fresh-patch-dir-01
  <MACHINE>\CodexSandboxUsers:(OI)(CI)(M)
  <MACHINE>\CodexSandboxOffline:(OI)(CI)(M)
  ...
```

The exact printed rights may vary.

The key point is:

- the direct child now has explicit inheritable sandbox `Modify`
