Many user and group management functions require JIRA administrative access to perform.  As such, these functions cannot be performed with a JIRA session.

If you receive a 401 - Unauthorized error when attempting to manage users or groups, try passing credentials via the -Credential parameter.

## Creating Users

Creating users in JIRA is pretty simple with the New-JiraUser function:

```powershell
New-JiraUser -UserName powershell -EmailAddress powershell@example.com -DisplayName 'PowerShell'
```

Using this function, the user's password is randomly generated, and the user receives a notification e-mail.  Use -Notify $false to avoid notifying the user.

I have not been able to test this function against a delegated authentication service (in an environment where users sign into JIRA with Active Directory or other directory credentials).  If you are able to test this functionality and confirm that it does or does not work, please let me know, and I can update this documentation accordingly.

## Deleting Users

Deleting users in JIRA is typically a Bad Idea if the user has made any contributions at all to your JIRA instance - reporting issues, leaving comments, anything.  The preferred method of decommissioning a user in JIRA is to deactivate the user.

Unfortunately, at this time, JIRA's REST API does not provide support for deactivating user accounts.  Atlassian has two open issues ([JRA-37294](https://jira.atlassian.com/browse/JRA-37294]) and [JRA-36639](https://jira.atlassian.com/browse/JRA-36639)) regarding support for this.

This means that PSJira is not the preferred method to de-provision user accounts right now.

If you're sure you want to delete a user, you can use Remove-JiraUser to do so:

```powershell
Remove-JiraUser -User powershell
```
## Group Membership

To obtain current members of a group in JIRA, you can use Get-JiraGroupMember:

```powershell
Get-JiraGroupMember -Group 'jira-users'
```

This function supports the -MaxResults and -StartIndex parameters to limit or page through search results.  See [[Working with Issues]] for more details.

Adding and removing users from groups can also be done easily with their respective functions:

```powershell
Add-JiraGroupMember -Group 'jira-users' -User 'powershell' -Credential (Get-Credential)
Remove-JiraGroupMember -Group 'jira-users' -User 'powershell' -Credential (Get-Credential)
```

## Managing Groups

### Creating Groups

```powershell
# Create a group...
New-JiraGroup -GroupName 'PowerShell-Group' -Credential (Get-Credential)

# ...and delete it again
Remove-JiraGroup -Group `PowerShell-Group` -Credential (Get-Credential)
```
