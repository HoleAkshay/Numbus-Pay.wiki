## Role-based access control in Microsoft Entra ID
>This article describes how to understand Microsoft Entra role-based access control. Microsoft Entra roles allow you to grant granular permissions to your admins, abiding by the principle of least privilege. Microsoft Entra built-in and custom roles operate on concepts similar to those you find in [the role-based access control system for Azure resources](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview) (Azure roles). The [difference between these two role-based access control systems](https://learn.microsoft.com/en-us/azure/role-based-access-control/rbac-and-directory-admin-roles) is:
>* Microsoft Entra roles control access to Microsoft Entra resources such as users, groups, and applications using the Microsoft Graph API
>* Azure roles control access to Azure resources such as virtual machines or storage using Azure Resource Management
>Both systems contain similarly used role definitions and role assignments. However, Microsoft Entra role permissions can't be used in Azure custom roles and vice versa.
>
>
>**Understand Microsoft Entra role-based access control**
>
>Microsoft Entra ID supports two types of roles definitions:
>
>* [Built-in roles](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/permissions-reference)
>* [Custom roles](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/custom-create)

## Role definition
>A role definition, or role, is a collection of permissions. A role definition lists the operations that can be performed on Microsoft Entra resources, such as create, read, update, and delete. There are two types of roles in Microsoft Entra ID:
>
>* Built-in roles created by Microsoft that can't be changed.
>* Custom roles created and managed by your organization.


>The following diagram shows an example of a role assignment. In this example, Chris has been assigned the App Registration Administrator custom role at the scope of the Contoso Widget Builder app registration. The assignment grants Chris the permissions of the App Registration Administrator role for only this specific app registration.

![rbac-overview](https://github.com/HoleAkshay/Numbus-Pay/assets/166587056/1cd6b479-b704-4d0f-aa57-de770da0b9ba)

## Role assignment
>A role assignment is a Microsoft Entra resource that attaches a role definition to a security principal at a particular scope to grant access to Microsoft Entra resources. Access is granted by creating a role assignment, and access is revoked by removing a role assignment. At its core, a role assignment consists of three elements:
>
>* Security principal - An identity that gets the permissions. It could be a user, group, or a service principal.
>* Role definition - A collection of permissions.
>* Scope - A way to constrain where those permissions are applicable.
>
>You can [create role assignments](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/manage-roles-portal) and [list the role assignments](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/view-assignments) using the Microsoft Entra admin center, [Microsoft Graph PowerShell](https://learn.microsoft.com/en-us/powershell/microsoftgraph/overview), or Microsoft Graph API. Azure CLI is not supported for Microsoft Entra role assignments.
