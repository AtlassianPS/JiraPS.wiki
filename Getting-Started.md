## Initial setup

First, you'll need to configure your Jira server using Set-JiraConfigServer.  See the [[Configuration]] page for more details on PSJira's configuration file.

```powershell
Set-JiraConfigServer -Server https://example.jira.com
```

Next up, create a PSJira session with your Jira credentials.  You will need to do this each time you start a new PowerShell session (or add this to your PowerShell profile).  See the [[Security]] page for more information on sessions and security.

```powershell
New-JiraSession -Credential (Get-Credential)
```

## Basic usage

Getting a JIRA issue by key:

```powershell
Get-JiraIssue -Key JRA-001
```

Searching for a JIRA issue via [JQL](https://confluence.atlassian.com/display/JIRA/Advanced+Searching):

```powershell
Get-JiraIssue -Query 'project = "TEST"'
```

Adding a comment to an issue:

```powershell
Get-JiraIssue JRA-001 | Add-JiraIssueComment 'Test comment from PowerShell'
```

or

```powershell
Add-JiraIssueComment 'Test comment from PowerShell again' -Issue JRA-001
```