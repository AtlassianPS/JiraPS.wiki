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

### Adding comments

```powershell
# These two lines are identical
Add-JiraIssueComment -Issue TEST-01 -Comment "Test comment from PowerShell"

Get-JiraIssue TEST-01 | Add-JiraIssueComment "Test comment from PowerShell (again)"
```