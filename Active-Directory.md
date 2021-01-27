```csharp
public class ActiveDirectoryRepository : IActiveDirectoryRepository
{
    private readonly string _domainServerName = "server.gg.somedomain.ru";
    private readonly string _domainContainerRoot = "DC=aa, DC=somedomain, DC=ru";
    private readonly string _groupName = "GroupName";

    public ActiveDirectoryRepository()
    {
    }

    public IList<AppUserDTO> GetUsers(string organizationName)
    {
        var users = new List<AppUserDTO>();

        var principalContext = new PrincipalContext(ContextType.Domain, _domainServerName, _domainContainerRoot, ContextOptions.Negotiate);

        var group = GroupPrincipal.FindByIdentity(principalContext, _groupName);

        foreach (var principal in group.Members)
        {
            var company = GetProperty(principal, "company");

            if (company.Contains(organizationName, StringComparison.OrdinalIgnoreCase))
            {
                users.Add(new AppUserDTO()
                {
                    LastName = principal.Description,
                    UserName = principal.SamAccountName,
                    CreateDate = DateTime.Parse(GetProperty(principal, "whenCreated"), new CultureInfo("ru-RU").DateTimeFormat),
                    LastLoginDate = (principal as AuthenticablePrincipal).LastLogon
                });
            }
        }

        return users;
    }

    private string GetProperty(Principal principal, string property)
    {
        var directoryEntry = principal.GetUnderlyingObject() as DirectoryEntry;

        if (directoryEntry.Properties.Contains(property))
            return directoryEntry.Properties[property].Value.ToString();
        else
            return string.Empty;
    }
}
```