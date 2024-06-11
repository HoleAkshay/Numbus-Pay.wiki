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

&nbsp;

&nbsp;

## Steps For Create Application Roles and Use Them In Token 

>1. Browse to Identity > Applications > App registrations and then select the application you want to define app roles in 
>
>2. Under manage select App roles, and then select Create app role. 
>
![app-roles-overview-pane](https://github.com/HoleAkshay/Numbus-Pay/assets/166587056/0e410902-4095-44aa-a899-107adcadd95b)
>
>3. In the Create app role pane, enter the settings for the role. The table following the image describes each setting and their parameters.
>
>![app-roles-create-context-pane](https://github.com/HoleAkshay/Numbus-Pay/assets/166587056/be2b8bea-41e7-4b51-a878-bf346420dd4c)
>
>4. Select Apply to save your changes.
>When the app role is set to enabled, any users, applications or groups who are assigned has it included in their tokens. These can be access tokens when your app is the API being called by an app or ID tokens when your app is signing in a user. If set to disabled, it becomes inactive and no longer assignable. Any previous assignees will still have the app role included in their tokens, but it has no effect as it is no longer actively assignable.

## Assign application owner
>If you have not already done so, you'll need to assign yourself as the application owner.
>1. In your app registration, under Manage, select Owners, and Add owners.
>
>2. In the new window, find and select the owner(s) that you want to assign to the application. Selected owners appear in the right panel. Once done, confirm with Select. The app owner(s) will now appear in the owner's list.



## Assign app roles to applications
>Once you've added app roles in your application, you can assign an app role to a client app by using the Microsoft Entra admin center or programmatically by using [Microsoft Graph](https://learn.microsoft.com/en-us/graph/api/user-post-approleassignments). This is not to be confused with [assigning roles to users](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/manage-roles-portal).
>When you assign app roles to an application, you create application permissions. Application permissions are typically used by daemon apps or back-end services that need to authenticate and make authorized API call as themselves, without the interaction of a user.
>
>
>To assign app roles to an application by using the Microsoft Entra admin center:
>
>1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com/) as at least a [Cloud Application Administrator](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/permissions-reference#cloud-application-administrator).
>2. Browse to Identity > Applications > App registrations and then select All applications.
>3. Select All applications to view a list of all your applications. If your application doesn't appear in the list, use the filters at the top of the All applications list to restrict the list, or scroll down the list to locate your application.
>4. Select the application to which you want to assign an app role.
>5. Select API permissions > Add a permission.
>6. Select the My APIs tab, and then select the app for which you defined app roles.
>7. Under Permission, select the role(s) you want to assign.
>8. Select the Add permissions button complete addition of the role(s).

&nbsp;

&nbsp;

## Grant admin consent
>Because these are application permissions, not delegated permissions, an admin must grant consent to use the app roles assigned to the application.
>
>* In the app registration's API permissions pane, select Grant admin consent for <tenant name>.
>
>* Select Yes when prompted to grant consent for the requested permissions.
>
>The Status column should reflect that consent has been Granted for <tenant name>.

&nbsp;


## App roles vs. groups
>Though you can use app roles or groups for authorization, key differences between them can influence which you decide to use for your scenario.
>
 | Category              | Description      |
 | --------------------- | -----------------|
 |They're specific to an application and are defined in the app registration. They move with the application.|They aren't specific to an app, but to a  Microsoft Entra tenant.|
 |App roles are removed when their app registration is removed.|Groups remain intact even if the app is removed.|
 |Provided in the roles claim.|Provided in groups claim.|

&nbsp;

&nbsp;

## Assign users and groups to Microsoft Entra roles
>Once you've added app roles in your application, you can assign users and groups to [Microsoft Entra roles](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/permissions-reference). Assignment of users and groups to roles can be done through the portal's UI, or programmatically using [Microsoft Graph](https://learn.microsoft.com/en-us/graph/api/user-post-approleassignments). When the users assigned to the various roles sign in to the application, their tokens will have their assigned roles in the roles claim.

>
>To assign users and groups to roles by using the Microsoft Entra admin center:
>
>1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com/) as at least a [Cloud Application Administrator]
>(https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/permissions-reference#cloud-application-administrator).
>2. If you have access to multiple tenants, use the Settings icon  in the top menu to switch to the tenant containing the app registration from the Directories + subscriptions menu.
>3. Browse to Identity > Applications > Enterprise applications.
>4 Select All applications to view a list of all your applications. If your application doesn't appear in the list, use the filters at the top of the All applications list to restrict the list, or scroll down the list to locate your application.
>5. Select the application in which you want to assign users or security group to roles.
>6. Under Manage, select Users and groups.
>7. Select Add user to open the Add Assignment pane.
>8. Select the Users and groups selector from the Add Assignment pane. A list of users and security groups is displayed. You can search for a certain user or group and select multiple users and groups that appear in the list.
>9. Once you've selected users and groups, select the Select button to proceed.
>10. Select Select a role in the Add assignment pane. All the roles that you've defined for the application are displayed.
>11. Choose a role and select the Select button.
>12. Select the Assign button to finish the assignment of users and groups to the app.