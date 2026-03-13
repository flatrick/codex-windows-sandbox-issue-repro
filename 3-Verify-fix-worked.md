# Verify The Fix Worked

## What Counts As Success

The mitigation worked only if a real Codex session can now do repeated `apply_patch` calls inside the same direct child of the workspace root.

Anything less is incomplete evidence.

## Re-Inspect The ACL First

Before retrying Codex, inspect the repaired direct child:

```powershell
$Workspace = 'C:\work\example-repo'
$FailingChild = Join-Path $Workspace 'fresh-patch-dir-01'
icacls $FailingChild
Get-Acl $FailingChild | Format-List Owner,AccessToString
```

Expected shape:

- explicit sandbox allow entries are present
- those entries are inheritable to child files and child directories

The exact text may vary by Windows version and localization.

## Count A Step Only If `apply_patch` Really Ran

Count a step only if:

- Codex output shows `apply_patch`

Reject the step if Codex output shows:

- `shell_command`
- PowerShell
- Node.js
- Python
- any other non-`apply_patch` write path

## Use Fresh File Names For Verification

Do not reuse old file names.

Use fresh names such as:

- `retry-a.txt`
- `retry-b.txt`
- `nested-after-fix.txt`

## Step 1: Retry The Repaired Direct Child

Ask Codex:

```text
Use your internal apply_patch tool, not shell commands.
Create the file `fresh-patch-dir-01/retry-a.txt` with the exact contents:

retry a after fix
```

Expected result:

- success
- Codex output shows `apply_patch`

## Step 2: Retry The Same Direct Child Again

Ask Codex:

```text
Use your internal apply_patch tool, not shell commands.
Create the file `fresh-patch-dir-01/retry-b.txt` with the exact contents:

retry b after fix
```

Expected result:

- success
- Codex output shows `apply_patch`

If Step 1 succeeds but Step 2 fails with the same sandbox refresh error, the mitigation did not hold.

## Step 3: Optional Nested Comparison

Run this only if you already have a known-good direct child.

Replace `existing-good-parent` below with that real folder name.

Ask Codex:

```text
Use your internal apply_patch tool, not shell commands.
Create the file `existing-good-parent/sandbox-owned-subdir-01/nested-after-fix.txt` with the exact contents:

nested patch after fix
```

Expected result:

- success
- Codex output shows `apply_patch`

If you do not have a known-good direct child, skip this step and say so in the bug report.

## What Counts As Verified

The fix is verified only if:

- the repaired direct child shows explicit sandbox allow entries
- `retry-a.txt` succeeds
- `retry-b.txt` succeeds
- Codex used `apply_patch`
- the nested comparison also succeeds, or you clearly recorded that it was not available

## What Does Not Prove The Fix

These are not enough by themselves:

- `icacls` output looks reasonable
- `Get-Acl` output looks reasonable
- a PowerShell temp-file write works
- a Node.js or shell write works
- Codex can patch the workspace root but not the repaired direct child

The authoritative signal is repeated success from internal `apply_patch`.

## What To Capture

Capture:

- Codex version
- ACL output for the repaired direct child
- proof that Codex used `apply_patch`
- whether `retry-a.txt` succeeded
- whether `retry-b.txt` succeeded
- whether the nested comparison was available
- whether the nested comparison succeeded
