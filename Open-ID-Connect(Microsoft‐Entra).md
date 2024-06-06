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



