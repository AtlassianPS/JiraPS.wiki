## Configuration file
PSJira stores a single configuration file, config.xml, in the root of its module location.  This configuration file stores any settings necessary for PSJira, which currently is only the URL of your Jira server.

## Defining your Jira server
Before using PSJira, you'll need to define the URL to the instance of Jira you'd like to point it towards:

```PowerShell
Set-JiraConfigServer https://jira.example.com:8080
```

You can retrieve this server easily as well using Get-JiraConfigServer:

```PowerShell
Get-JiraConfigServer
```