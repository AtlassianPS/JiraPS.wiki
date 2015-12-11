## Finding issues

Use Get-JiraIssue to...get...JIRA issues.

At present, there are four ways you can get a reference to an issue in JIRA:

### Issue key

This is possibly the simplest way to return a single issue from JIRA.

```powershell
# Get JIRA issue with key TEST-01
Get-JiraIssue -Key TEST-01
```

### Issue ID

In addition to a key, each JIRA issue contains an internal ID number. This is not often used since it's exposed through JIRA's Web interface.

```powershell
# Get JIRA issue with id 109
Get-JiraIssue -Key 109
```

### JIRA Query Language (JQL)

[JQL](https://confluence.atlassian.com/display/JIRA/Advanced+Searching) is a query language similar to SQL in theory, but with rather different syntax.  JQL is currently the only way to search JIRA for issues through PSJira.

```powershell
# Returns all issues created by replicaJunction
Get-JiraIssue -Query "reporter in (replicaJunction)"
```

One of the easiest ways to get used to JQL is to use the search functions in JIRA's Web interface, then click the "Advanced" button to switch your search query from interactive buttons to a long string. This will show you the raw JQL for your current search, which can be copied and pasted directly into the -Query parameter here.

```powershell
# Issues created in the last week
Get-JiraIssue -Query "created >= -7d"

# Issues created by replicaJunction in the last week
Get-JiraIssue -Query "created >= -7d AND reporter in (replicaJunction)"
```

For further reading on JQL, check out [Atlassian's guide on JQL.](https://confluence.atlassian.com/display/JIRA/Advanced+Searching).

By default, a search by JQL will return all JIRA results that match the provided query.  If you use a very general query (something like "all issues created after January 1, 2000") or you have a large number of JIRA issues, this can take quite some time.  You can limit the search to only a certain number of results by using the -MaxResults parameter:

```powershell
# Only return the first 50 search results
Get-JiraIssue -Query "created >= 2000-01-01" -MaxResults 50
```

If you'd like to "page" through search results, you can combine the -MaxResults parameter with the -StartIndex parameter:
```powershell
# Return the first 50 search results...
Get-JiraIssue -Query "created >= 2000-01-01" -MaxResults 50

# ...and the next 25 after that.
Get-JiraIssue -Query "created >= 2000-01-01" -MaxResults 25 -StartIndex 50
```

StartIndex is zero-based.

### Filters

PSJira can return all issues matching a given filter, provided the filter ID.

Presently, JIRA's REST API does not provide a method to search for a filter name.  A simple way to get a filter's ID number is to load the filter in JIRA's Web interface, then check the URL of the page you're viewing.  The filter ID is typically at the end of the URL (look for the text filter=12345).

```powershell
# Get all JIRA issues from filter 12345
Get-JiraIssue -Filter 12345
```

The -MaxResults and -StartIndex parameters can also be used with filters.

## Modifying issues

These functions are written to feel as much like native PowerShell as possible. You can use these functions individually, but they also work together through the pipeline. Some examples of each use are provided.

```powershell
# Change the issue summary
Get-JiraIssue -Key TEST-01 | Set-JiraIssue -Summary 'Modified issue summary'

# Edit the description of an issue (in this case, appending to the existing description)
$issue = Get-JiraIssue -Key TEST-01
Set-JiraIssue -Issue $issue -Description "$($issue.Description)`n`nEdit: Also foo."

# Assign an issue
Set-JiraIssue -Issue TEST-01 -Assignee replicaJunction
```

### Adding comments

```powershell
# These two lines are identical...well, except for the text.
Add-JiraIssueComment -Issue TEST-01 -Comment "Test comment from PowerShell"
Get-JiraIssue TEST-01 | Add-JiraIssueComment "Test comment from PowerShell (again)"
```

Here's a slightly more advanced example: search for all issues containing a specific phrase, and add a comment to them.

```powershell
Get-JiraIssue -Query "text ~ "phrase" | Add-JiraIssueComment "'Phrase' is no longer available; this has been replaced by 'Magic.'"
```

### Issue transitions

Transitions still need a bit of work to make them a bit more user-friendly. The functionality is all here, though.

```powershell
# First, check what transitions are available to an issue
Get-JiraIssue TEST-01 | Select-Object -ExpandProperty Transition

# Assuming a transition with ID '11' is available...
Get-JiraIssue TEST-01 | Invoke-JiraIssueTransition -Transition 11
```

If you attempt to invoke a transition that the issue doesn't support, an exception will be thrown and no changes will be made to JIRA.

## Creating Issues

A lot of data is necessary in order to create issues in JIRA, and in some environments, there are even some custom fields marked as mandatory. Before creating an issue, we can get some metadata about the project and issue type, in order to find out which fields we need to provide to create an issue:

```powershell
# This returns all available fields when creating an issue
Get-JiraIssueCreateMetadata -Project TEST -IssueType Bug

# Show only the required fields
Get-JiraIssueCreateMetadata -Project TEST -IssueType Bug | ? {$_.Required -eq $true}
```

Armed with this information, you can create an issue in JIRA. If any custom fields are required, you can use a hashtable to provide them, identified by either the field name or the field ID.

```powershell
# Here's an instance of creating an issue with no custom fields
New-JiraIssue -Project TEST -IssueType Bug -Priority 1 -Summary 'Test issue from PowerShell' -Description 'This is test.  This is only a test.'

# In this example, some custom fields are also provided.
# Note that you can identify custom fields either by their name or their ID.
New-JiraIssue -Project TEST -IssueType Bug -Priority 1 -Summary 'Test issue from PowerShell' -Description 'This is a test issue created from the PSJira module in PowerShell.' -Fields @{
    'Custom Field Name 1'='foo'
    'customfield_10001'='bar';
}
```
