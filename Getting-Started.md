First, you'll need to configure your Jira server using Set-JiraConfigServer.  See the [[Configuration]] page for more details on PSJira's configuration file.

```powershell
Set-JiraConfigServer -Server https://example.jira.com
```

Next up, create a PSJira session with your Jira credentials.  See the [[Security]] page for more information on sessions and security.

```powershell
New-JiraSession -Credential (Get-Credential)
```