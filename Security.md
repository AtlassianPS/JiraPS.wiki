# Security

## Supported authentication types

At present, PSJira supports HTTP Basic authentication, and session-based authentication (using cookies).  JIRA does provide support for OAuth; support for this in PSJira is in the works, but isn't ready to go yet.

**HTTP Basic authentication uses a weak encryption method to transmit credentials.  If you are at all concerned about security, do not use this on an instance of JIRA that does not use HTTPS traffic!**

## Using HTTP Basic authentication

Every function in PSJira has a -Credential parameter, which allows you to pass a PSCredential object to your JIRA server.  This is transmitted over HTTP Basic authentication, using the [Authorization header](http://www.w3.org/Protocols/HTTP/1.0/spec.html#Authorization).  You can pass a Credential object to each function to authenticate separately for each API call.

## Creating a PSJira session

If you prefer not to constantly pass your credentials around, PSJira also supports persistent Web sessions using cookies.  You can create a PSJira session, which is stored in the module's PrivateData, and PSJira will fall back on that session object when no credentials are provided.

```powershell
New-JiraSession -Credential (Get-Credential myjirauser)
```

To obtain information about the saved JIRA session, use Get-JiraSession:

```powershell
Get-JiraSession
```

By default, JIRA automatically times out open sessions after 5 hours (though that can be [configured](https://confluence.atlassian.com/display/JIRAKB/How+to+change+the+default+session+timeout)).  To manually close a saved PSJira session before then, use Remove-JiraSession:

```powershell
Remove-JiraSession
```

For even easier authentication, it's possible to add New-JiraSession to your PowerShell profile, which should cause PSJira to create a Web session each time PowerShell starts.  You can use PowerShell's Export-CliXml or ConvertFrom-SecureString to save secured credentials to disk, then read them in your profile with Import-CliXml or ConvertTo-SecureString.

For example, this is how to pass credentials for non interactive user. (scripting/automation)
It must be generated with the user who will run the task.

First, create your cred.txt file
```powershell
$passwd = ConvertTo-SecureString “PlainTextPassword” -AsPlainText -Force
$encrypted = ConvertFrom-SecureString -secureString $passwd
$encrypted | Set-Content cred.txt
```


Then, call your credential from your text file in your .ps1 : 
```powershell
$secure = get-content cred.txt | convertto-securestring
$cred = New-Object System.Management.Automation.PSCredential ("User", $secure)
New-JiraSession -Credential $cred
```