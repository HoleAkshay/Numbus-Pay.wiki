## What is OpenID Connect
>    OpenID Connect is an interoperable authentication protocol based on the OAuth 2.0 framework of specifications (IETF RFC 6749 and 6750). It simplifies the way to verify the identity of users based on the authentication performed by an Authorization Server and to obtain user profile information in an interoperable and REST-like manner.
>
>    OpenID Connect enables application and website developers to launch sign-in flows and receive verifiable assertions about users across Web-based, mobile, and JavaScript clients. And the specification suite is extensible to support a range of optional features such as encryption of identity data, discovery of OpenID Providers, and session logout.
>
>    OIDC is one of the newest security protocols and was designed to protect browser-based applications, APIs, and mobile native applications. It delegates user authentication to the service provider that hosts the user account and authorizes third-party applications to access the user’s account.


## OIDC Example
>For example, there are currently two ways of creating a Spotify account. You can register with Spotify or you can sign on through Facebook. Facebook sends your name and email address to Spotify, which uses that information to authenticate you.

## How OpenID Connect Works
>    OpenID Connect enables an Internet identity ecosystem through easy integration and support, security and privacy-preserving configuration, interoperability, wide support of clients and devices, and enabling any entity to be an OpenID Provider (OP).
>

<img width="677" alt="OIDC_diagram" src="https://github.com/HoleAkshay/Numbus-Pay/assets/166587056/7182bfe3-4315-4ca3-b14e-e4c7d7da2111">

**The OpenID Connect protocol, in abstract, follows these steps:**
>1. End user navigates to a website or web application via a browser.
>2. End user clicks sign-in and types their username and password.
>3. The RP (Client) sends a request to the OpenID Provider (OP)
>4. The OP authenticates the User and obtains authorization.
>5. The OP responds with an Identity Token and usually an Access Token.
>6. The RP can send a request with the Access Token to the User device.
>7. The UserInfo Endpoint returns Claims about the End-User.

## What are the benefits of SSO?
>**No more managing passwords**
>
>SSO not only increases employee productivity by reducing the time they must spend signing on and dealing with passwords, but it also improves the customer experience. It’s known that many customers abandon their carts because of forgotten passwords. SSO creates a more seamless experience with less frustration, which results in customer loyalty, higher conversion rates, and enhanced brand visibility.

>**Higher security**
>
>SSO also significantly decreases the likelihood of a password-related hack. With SSO, users only need to remember a single password for all their applications and are less likely to reuse passwords or write them down, which reduces the risk of theft. Easy access is particularly valuable for employees that are in the field or working from multiple devices.

>**Improved user experience**
>
>Using SSO can decrease IT costs by reducing the number of required passwords to just one, and can also be used to strengthen B2B partnerships. Using federated SSO (or federated identity management) can help separate organizations and third parties, such as application vendors or partners, share identities and authenticate users across domains. When two domains are federated, a user can authenticate to one domain and then access resources in the other domain without having to sign on again.

## Protocol flow: Sign-in
>The following diagram shows the basic OpenID Connect sign-in flow. The steps in the flow are described in more detail in later sections of the article


![convergence-scenarios-webapp](https://github.com/HoleAkshay/Numbus-Pay/assets/166587056/a0d615cf-e070-417c-bff8-6b58d41ff0c5)


# Microsoft‐Entra

## What is Microsoft Entra ID?
>Microsoft Entra ID is a cloud-based identity and access management service that your employees can use to access external resources. Example resources include Microsoft 365, the Azure portal, and thousands of other SaaS applications.
>
>Microsoft Entra ID also helps them access internal resources like apps on your corporate intranet, and any cloud apps developed for your own organization. To learn how to create a tenant, see [Quickstart: Create a new tenant in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/fundamentals/create-new-tenant).
>
>To learn the differences between Active Directory and Microsoft Entra ID, see [Compare Active Directory to Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/fundamentals/compare). You can also refer to [Microsoft Cloud for Enterprise Architects Series](https://learn.microsoft.com/en-us/microsoft-365/solutions/cloud-architecture-models) posters to better understand the core identity services in Azure like Microsoft Entra ID and Microsoft-365.


## What are the Microsoft Entra ID licenses?
>**Microsoft Entra ID Free**. Provides user and group management, on-premises directory synchronization, basic reports, self-service password change for cloud users, and single sign-on across Azure, Microsoft 365, and many popular SaaS apps.
>
>**Microsoft Entra ID P1**. In addition to the Free features, P1 also lets your hybrid users access both on-premises and cloud resources. It also supports advanced administration, such as dynamic groups, self-service group management, Microsoft Identity Manager, and cloud write-back capabilities, which allow self-service password reset for your on-premises users.
>
>**Microsoft Entra ID P2**. In addition to the Free and P1 features, P2 also offers [Microsoft Entra ID Protection](https://learn.microsoft.com/en-us/entra/id-protection/overview-identity-protection) to help provide risk-based Conditional Access to your apps and critical company data and [Privileged Identity Management](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-getting-started) to help discover, restrict, and monitor administrators and their access to resources and to provide just-in-time access when needed.

## Features work in Microsoft Entra ID
>
| Category              | Description      |
| --------------------- | ------------- |
|Application management | Manage your cloud and on-premises apps using Application Proxy, single sign-on, the My Apps portal, and Software as a Service (SaaS) apps. For more information, see [How to provide secure remote access to on-premises applications](https://learn.microsoft.com/en-us/entra/identity/app-proxy) and [Application Management documentation](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/). |
| Authentication        | Manage Microsoft Entra self-service password reset, Multifactor Authentication, custom banned password list, and smart lockout. For more information, see [Microsoft Entra authentication documentation](https://learn.microsoft.com/en-us/entra/identity/authentication/). |
| Microsoft Entra ID for developers | Build apps that sign in all Microsoft identities, get tokens to call Microsoft Graph, other Microsoft APIs, or custom APIs. For more information, see [Microsoft identity platform (Microsoft Entra ID for developers)](https://learn.microsoft.com/en-us/entra/identity-platform/).|
| Business-to-Business (B2B)| Manage your guest users and external partners, while maintaining control over your own corporate data. For more information, see [Microsoft Entra B2B documentation](https://learn.microsoft.com/en-us/entra/external-id/). |
| Business-to-Customer (B2C) |Customize and control how users sign up, sign in, and manage their profiles when using your apps. For more information, see [Azure Active Directory B2C documentation](https://learn.microsoft.com/en-us/azure/active-directory-b2c/). |
| Conditional Access | Manage access to your cloud apps. For more information, see [Microsoft Entra Conditional Access documentation](https://learn.microsoft.com/en-us/entra/identity/conditional-access/).|
| Device Management | anage how your cloud or on-premises devices access your corporate data. For more information, see [Microsoft Entra Device Management documentation](https://learn.microsoft.com/en-us/entra/identity/devices/). |
| Domain services | Join Azure virtual machines to a domain without using domain controllers. For more information, see [Microsoft Entra Domain Services documentation](https://learn.microsoft.com/en-us/entra/identity/domain-services/). |
| Enterprise users | Manage license assignments, access to apps, and set up delegates using groups and administrator roles. For more information, see [Microsoft Entra user management documentation](https://learn.microsoft.com/en-us/entra/identity/users/). |
| Hybrid identity | Use Microsoft Entra Connect and Connect Health to provide a single user identity for authentication and authorization to all resources, regardless of location (cloud or on-premises). For more information, see [Hybrid identity documentation](https://learn.microsoft.com/en-us/entra/identity/hybrid/). |
| Identity governance | Microsoft Entra ID P2 includes basic capabilities for privileged identity management (PIM), access reviews and entitlement management. Microsoft Entra ID Governance customers can manage their organization's identities and access through comprehensive employee, business partner, vendor, service, and app controls. For more information, see [Microsoft Entra ID Governance documentation](https://learn.microsoft.com/en-us/entra/id-governance/identity-governance-overview) and [features by license](https://learn.microsoft.com/en-us/entra/id-governance/licensing-fundamentals#features-by-license). |
| Identity protection | Detect potential vulnerabilities affecting your organization's identities, configure policies to respond to suspicious actions, and then take appropriate action to resolve them. For more information, see [Microsoft Entra ID Protection](https://learn.microsoft.com/en-us/entra/id-protection/). |
| Managed identities for Azure resources | Provide your Azure services with an automatically managed identity in Microsoft Entra ID that can authenticate any Microsoft Entra-supported authentication service, including Key Vault. For more information, see [What is managed identities for Azure resources?](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview). |
| Privileged identity management (PIM) | Manage, control, and monitor access within your organization. This feature includes access to resources in Microsoft Entra ID and Azure, and other Microsoft Online Services, like Microsoft 365 or Intune. For more information, see [Microsoft Entra Privileged Identity Management](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/). |
| Monitoring and health | Gain insights into the security and usage patterns in your environment. For more information, see [Microsoft Entra monitoring and health](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/). |
| Workload identities | Give an identity to your software workload (such as an application, service, script, or container) to authenticate and access other services and resources. For more information, see [workload identities faqs](https://learn.microsoft.com/en-us/entra/workload-id/workload-identities-faqs). |


## Microsoft Entra authentication
>One of the main features of an identity platform is to verify, or authenticate, credentials when a user signs in to a device, application, or service. In Microsoft Entra ID, authentication involves more than just the verification of a username and password. To improve security and reduce the need for help desk assistance, Microsoft Entra authentication includes the following components:

## Application management in Microsoft Entra ID
>Application management in Microsoft Entra ID is the process of creating, configuring, managing, and monitoring applications in the cloud. When an [application](https://learn.microsoft.com/en-us/entra/identity-platform/app-objects-and-service-principals) is registered in a Microsoft Entra tenant, users who are already assigned to it can securely access it. Many types of applications can be registered in Microsoft Entra ID. For more information, see [Application types for the Microsoft identity platform](https://learn.microsoft.com/en-us/entra/identity-platform/v2-app-types).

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


## Authenticate applications and users with Microsoft Entra ID
>A primary Microsoft Entra ID function for apps is authentication, the process in which users declare their identity with a personal identifier, like a username or email address. Proof of the identity is provided. The proof could be a password, multifactor authentication artifact, a biometric, or passwordless consent.

&nbsp;

&nbsp;

#  Secure Java Spring Boot apps using Microsoft Entra ID
>This article demonstrates a Java Spring Boot web app that signs in users on your Microsoft Entra ID tenant using the [Microsoft Entra ID Spring Boot Starter client library for Java](https://mvnrepository.com/artifact/com.azure.spring/spring-cloud-azure-starter-active-directory). It uses the OpenID Connect protocol.

![topology-spring](https://github.com/HoleAkshay/Numbus-Pay/assets/166587056/1628ce78-0ead-4844-8fd5-8928202c5e1c)

>The client app uses the Microsoft Entra ID Spring Boot Starter client library for Java to sign-in a user and obtain an ID token from Microsoft Entra ID. The ID token proves that the user is authenticated with Microsoft Entra ID and enables the user to access protected routes.


## Register the sample applications with your Microsoft Entra ID tenant

&nbsp;

### Register the app (java-spring-webapp-auth)
>1. Navigate to the [Azure portal](https://portal.azure.com/) and select Microsoft Entra ID.

>2. Select App Registrations on the navigation pane, then select New registration.
<img src="https://github.com/HoleAkshay/Numbus-Pay/assets/166587056/a60e10d0-5b05-43b4-8be0-4b77cbf9703c" alt="AppRegistration" width="600"/>

&nbsp;
>3. In the Register an application page that appears, enter the following application registration information:
>
>In the **Name** section, enter a meaningful application name for display to users of the app - for example, java-spring-webapp-auth.
>Under Supported account types, select Accounts in this organizational directory only.
>In the **Redirect URI** (optional) section, select Web in the combo-box and enter the following redirect URI: 
>
>
>Format of Redirect URI
>```
>http://localhost:8080/login/oauth2/code/{registrationId}
>```
>
>**Note:** Always use a unique registration ID for your app.
&nbsp;
<img src="https://github.com/HoleAkshay/Numbus-Pay/assets/166587056/a33c1b4d-e02b-4539-b77e-9088743f9ecc" alt="AppRegistration2" width="600"/>

&nbsp;

>4. Select Register to create the application.
>5. On the app's registration page, find and copy the Application (client) ID value to use later. You use this value in your app's configuration file or files.
>
<img src="https://github.com/HoleAkshay/Numbus-Pay/assets/166587056/57d17ecc-4403-4d3e-a7f4-c49c2d3a0605" alt="AppHomePage" width="600"/>

>6. On the app's registration page, select Certificates & secrets on the navigation pane to open the page where you can generate secrets and upload certificates.
>
>7. In the Client secrets section, select New client secret.
<img src="https://github.com/HoleAkshay/Numbus-Pay/assets/166587056/e030b9b1-dc43-443f-9558-be48e011d51d" alt="AddClientSecrets" width="600"/>

>8. Type a description - for example, app secret.
>
>9. Select one of the available durations: In 1 year, In 2 years, or Never Expires.
>
>10. Select Add. The generated value is displayed.
>
>11. Copy and save the generated value for use in later steps. You need this value for your code's configuration files. This value isn't displayed again, and you can't retrieve it by any other means. So, be sure to save it from the Azure portal before you navigate to any other screen or pane.
>
<img src="https://github.com/HoleAkshay/Numbus-Pay/assets/166587056/5dea7dac-79f6-4c00-942d-a35656dcf045" alt="ClientSecret" width="700"/>

>**Note:** This value isn't displayed again, and you can't retrieve it by any other means. So, be sure to save it from the Azure portal before you navigate to any other screen or pane.

&nbsp;

&nbsp;

# Configure the app (java-spring-webapp-auth) to use your app registration

>1. Open the project in your IDE.
>
>2. Open the src\main\resources\application.properties file.
>
>3. Add the below properties in your application.properties file 
>
>```
>spring.security.oauth2.client.registration.{registrationId}.tenant-id={tenant-id}
>spring.security.oauth2.client.registration.{registrationId}.client-id={client-id}
>spring.security.oauth2.client.registration.{registrationId}.client-secret={client-secret}
>spring.security.oauth2.client.registration.{registrationId}.scope=openid, profile, email
>```
>
>**Note:** Replace all the details with your actual values.
>
>4. Add Issuer-URI in the properties file. It carries all the application details.
>```
>spring.security.oauth2.client.provider.nimpay.issuer-uri=https://login.microsoftonline.com/{tenant-id}/v2.0
>```
>To find issuer URI prepare well known URL 
>```
>https://login.microsoftonline.com/{tenant-id}/v2.0/.well-known/openid-configuration.
>```
>**Example**
>```
>https://login.microsoftonline.com/6d6a664a-b854-****-****-************/v2.0/.well-known/openid-configuration
>```
>
> **Run the sample code**








