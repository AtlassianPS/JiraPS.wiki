Welcome to the PSJira wiki!

## Installing PSJira

If you have access to the PowerShellGet module, it's very simple to install PSJira through the PowerShell Gallery:

```powershell
Install-Module PSJira
```

_Note: PSJira relies on a configuration file, which is automatically created at the same location as the module.  If you install the module to your Program Files directory, you may not receive an "Access Denied" error message when attempting to change configuration settings (like the server URL) as described below.  In that case, you may need to use an elevated PowerShell prompt to configure the module._

## Initial setup

After installing the module, you'll need to point PSJira to your JIRA server using Set-JiraConfigServer.  See the [[Configuration]] page for more details on PSJira's configuration file.

```powershell
Set-JiraConfigServer -Server 'https://example.jira.com'
```

Next up, create a PSJira session with your JIRA credentials.  You will need to do this each time you start a new PowerShell session (or add this to your PowerShell profile).  See the [[Security]] page for more information on sessions and security.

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
