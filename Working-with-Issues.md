## Finding issues

Use Get-JiraIssue to...get...JIRA issues.

At present, there are three ways you can get a reference to an issue in JIRA:

1. Issue key - TEST-01.
2. Issue ID - each issue contains an internal ID number. This is not often used since it's not publicly visible through JIRA's Web interface.
3. Using JQL.  This is presently the only method to search for issues matching a certain query.

```powershell
# Get JIRA issue with key TEST-01
Get-JiraIssue -Key TEST-01

# Get JIRA issue with id 109
Get-JiraIssue -Key 109
```

### JQL Examples

```powershell
# Issues created in the last week
Get-JiraIssue -Query "created >= -7d"

# Issues created by replicaJunction in the last week
Get-JiraIssue -Query "created >= -7d AND reporter in (replicaJunction)"

```

## Modifying issues

These functions are written to feel as much like native PowerShell as possible.  You can use these functions individually, but they also work fine through the pipeline.  Some examples of each use are provided.

```powershell
# Change the issue summary
Get-JiraIssue -Key TEST-01 | Set-JiraIssue -Summary 'Modified issue summary'

# Edit the description of an issue (in this case, appending to the existing description)
$issue = Get-JiraIssue -Key TEST-01
Set-JiraIssue -Issue TEST-01 -Description "$($issue.Description)`n`nEdit: Also foo."

# Assign an issue
```powershell
Set-JiraIssue -Issue TEST-01 -Assignee replicaJunction
```

### Adding comments

```powershell
# These two lines are identical
Add-JiraIssueComment -Issue TEST-01 -Comment "Test comment from PowerShell"

Get-JiraIssue TEST-01 | Add-JiraIssueComment "Test comment from PowerShell (again)"
```

Here's a slightly more advanced example: search for all issues containing a specific phrase, and add a comment to them.

```powershell
Get-JiraIssue -Query "text ~ "phrase" | Add-JiraIssueComment "'Phrase' is no longer available; this has been replaced by 'Magic.'"
```

### Issue transitions

Transitions still need a bit of work to make them a bit more user-friendly.  The functionality is all here, though.

```powershell
# First, check what transitions are available to an issue
Get-JiraIssue TEST-01 | Select-Object -ExpandProperty Transition

# Assuming a transition with ID '11' is available...
Get-JiraIssue TEST-01 | Invoke-JiraIssueTransition -Transition 11

# If you attempt to invoke a transition that the issue doesn't support, an exception will be thrown and no changes will be made to JIRA.

```