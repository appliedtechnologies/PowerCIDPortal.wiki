The apptech Power CID Portal seamlessly integrates with the Azure Active Directory of any tenant. This enables easy authentication and authorization of users and access to Dataverse environments without manual handling of credentials. The initial setup of the apptech Power CID Portal in a tenant requires a few steps, which are described below.
# Admin consent
A one-time grant of admin consent is required to use the apptech Power CID Portal in a tenant. This can be done either by an administrator personally or after prior request by a user (if enabled in the tenant). To grant admin consent, a role with rights to [grant rights to an application](https://learn.microsoft.com/en-us/azure/active-directory/roles/custom-consent-permissions) is usually required, such as a Global Administrator or Privileged Role Administrator.

The required admin consent includes the following permissions:
* Azure Service Management.
  * user_impersonation (Delegated)
    * Allows the application to access the Azure Management Service API acting as users in the organization.
    * The apptech Power CID Portal uses this authorization to retrieve general information from the tenant, such as their name and dataverse environments.
* Dataverse
  * user_impersonation (Delegated)
    * Allows the application to access Dataverse acting as users in the organization.
    * The apptech Power CID Portal uses this permission to gain access to the Dataverse environments. 
* Microsoft Graph
  * Application.Read.All (Delegated)
    * Allows the app to read applications and service principals on behalf of the signed-in user.
    * The apptech Power CID Portal uses this permission to query general information about the Azure Active Directory configuration of the application, such as the owners.
  * AppRoleAssignment.ReadWrite.All (Delegated)
    * Allows the app to manage permission grants for application permissions to any API (including Microsoft Graph) and application assignments for any app, on behalf of the signed-in user.
    * The apptech Power CID Portal uses this authorization to enable the control of user roles via its user interface.
  * User.Read.All (Delegated)
    * Allows the app to read the full set of profile properties, reports, and managers of other users in your organization, on behalf of the signed-in user.
    * The apptech Power CID portal uses this permission to query information about its users, such as their names and user roles.
  * email (Delegated)
    * Allows the app to read your users' primary email address
    * The apptech Power CID Portal uses this permission to query a user's email address. 

**Since all permissions are granted only on a delegated basis, the apptech Power CID Portal always acts in the context of the acting user and thus also with his respective personal permissions (does not apply to Dataverse operations).**

## Granting of admin consent by administrator directly
If an administrator wants to grant the required admin consent directly with a correspondingly authorized account, a regular login on the start page of the [apptech Power CID Portal](https://powercid.apptech.de/) is required here. The account used must have the necessary permissions to grant an admin consent. 

![Screenshot 2023-07-21 170358](https://github.com/appliedtechnologies/PowerCIDPortal/assets/65557623/11dd1318-4451-4228-a5e7-33f44e1b1173)

The option for granting admin consent then appears. The "Consent on behalf of your organization" checkbox must always be selected here.

![Screenshot 2023-07-21 155214](https://github.com/appliedtechnologies/PowerCIDPortal/assets/65557623/efd9b4c7-a66a-4902-b09d-57742bd0e2e3)

You will be redirected back to the apptech Power CID Portal home page. The admin consent was successfully granted. Subsequently, the [owners should be configured](#ownership).

## Granting of admin consent after request by a user

You will be redirected back to the apptech Power CID Portal home page. The admin consent was successfully granted. Subsequently, the [owners should be configured](#ownership).

# Ownership
## Unilateral synchronization of ownership and administrator role