First, you'll need to configure your Jira server using Set-JiraConfigServer.

```powershell
Set-JiraConfigServer -Server https://example.jira.com
```

See the [[Configuration]] page for more details on PSJira's configuration file.

Next up, create a PSJira session with your Jira credentials:

```powershell
New-JiraSession -Credential (Get-Credential)
```

See the [[Security]] page for more information on sessions and security.