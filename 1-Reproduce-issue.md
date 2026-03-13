# Reproduce The Issue

## Goal

Reproduce this Windows-only Codex failure:

```text
windows sandbox: setup refresh failed with status exit code: 1
```

This walkthrough is valid only if Codex writes through its internal `apply_patch` path.

## Before You Start

- use native Windows
- use a real Codex session
- keep `.git` and other intentionally blocked paths out of scope
- use a fresh disposable direct-child name for each run
- use an already known-good direct child for the nested comparison

Do not create a new "healthy" top-level folder just for this test.

If you do not already have a known-good direct child, skip the nested comparison and say so in the bug report.

## Copy/Paste Variables

Adjust these for your own machine:

```powershell
$Workspace = 'C:\work\example-repo'
$RunId = '01'
$FailingChildName = "fresh-patch-dir-$RunId"
$FailingChild = Join-Path $Workspace $FailingChildName
$HealthyParent = Join-Path $Workspace 'existing-good-parent'
```

Make sure the disposable direct child does not already exist:

```powershell
Test-Path $FailingChild
```

Expected result:

- `False`

If you see `True`, change `$RunId` and try again.

## Inspect The Full Parent Chain First

Run these commands before asking Codex to patch anything:

```powershell
whoami
whoami /groups
$Path = (Resolve-Path $Workspace).Path
while ($true) {
  icacls $Path
  $Parent = Split-Path -Path $Path -Parent
  if ([string]::IsNullOrWhiteSpace($Parent) -or $Parent -eq $Path) { break }
  $Path = $Parent
}
Get-Acl $Workspace | Format-List Owner,AccessToString
```

What to look for:

- every parent above the workspace root allows traversal
- the workspace root grants the sandbox identity effective `Modify`
- built-in names may be localized, so compare rights rather than labels

Stop here if:

- traversal is blocked anywhere above the workspace root
- the workspace root does not already allow sandbox `Modify`

That is a different problem.

## Count A Step Only If `apply_patch` Really Ran

Count a step only if:

- Codex output shows `apply_patch`

Reject the step if Codex output shows:

- `shell_command`
- PowerShell
- Node.js
- Python
- any other non-`apply_patch` write path

If Codex uses the wrong write path, stop and restart the step.

## Step 1: Root Probe

Ask Codex:

```text
Use your internal apply_patch tool, not shell commands.
Create the file `root-probe.txt` at the workspace root with the exact contents:

root probe
```

Expected result:

- success
- Codex output shows `apply_patch`

## Step 2: First Patch Into A Fresh Direct Child

Ask Codex:

```text
Use your internal apply_patch tool, not shell commands.
Create the file `fresh-patch-dir-01/file.txt` with the exact contents:

first direct-child patch
```

Replace `01` with your own run id if needed.

Expected result:

- success
- Codex output shows `apply_patch`

## Step 3: Second Patch Into The Same Direct Child

Ask Codex:

```text
Use your internal apply_patch tool, not shell commands.
Create the file `fresh-patch-dir-01/second.txt` with the exact contents:

second direct-child patch
```

Replace `01` with your own run id if needed.

Expected result if the issue reproduces:

- Codex fails
- the error text includes `windows sandbox: setup refresh failed with status exit code: 1`

If this step succeeds, the issue did not reproduce in this workspace state.

## Step 4: Nested Comparison Under A Known-Good Direct Child

Run this step only if you already have a known-good direct child.

Replace `existing-good-parent` below with that real folder name.

Ask Codex:

```text
Use your internal apply_patch tool, not shell commands.
Create the file `existing-good-parent/sandbox-owned-subdir-01/a.txt` with the exact contents:

nested patch a
```

Then ask Codex:

```text
Use your internal apply_patch tool, not shell commands.
Create the file `existing-good-parent/sandbox-owned-subdir-01/b.txt` with the exact contents:

nested patch b
```

Expected result:

- both nested patches succeed
- both steps show `apply_patch`

If you do not have a known-good direct child, skip this step and record that the nested comparison was not available.

## Inspect After The Failure

If Step 3 failed, capture:

```powershell
icacls $FailingChild
Get-Acl $FailingChild | Format-List Owner,AccessToString
```

If Step 4 was available, also capture:

```powershell
icacls $HealthyParent
Get-Acl $HealthyParent | Format-List Owner,AccessToString
```

## What Counts As A Reproduction

This is a successful reproduction only if all of the following are true:

- the root probe succeeded
- the first direct-child patch succeeded
- the second direct-child patch failed with the sandbox refresh error
- Codex used `apply_patch`
- the nested comparison also succeeded, or you clearly recorded that no known-good direct child was available

## What Does Not Count

These do not count:

- a PowerShell write failure
- a plain NTFS access denied error
- a failure caused by `.git` deny rules
- a run where Codex used shell commands instead of `apply_patch`
