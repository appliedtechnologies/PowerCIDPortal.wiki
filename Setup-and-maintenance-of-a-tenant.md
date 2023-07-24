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

The option for granting admin consent then appears. **The "Consent on behalf of your organization" checkbox must always be selected here.**

![Screenshot 2023-07-21 155214](https://github.com/appliedtechnologies/PowerCIDPortal/assets/65557623/efd9b4c7-a66a-4902-b09d-57742bd0e2e3)

You will be redirected back to the apptech Power CID Portal home page. The admin consent was successfully granted. Subsequently, the [owners should be configured](#ownership).

## Granting of admin consent after request by a user
[If this function is active in the Azure Active Directory](https://learn.microsoft.com/en-us/azure/active-directory/manage-apps/configure-admin-consent-workflow), a user without administrative permissions can request Admin Consent from their administrators. To do this, the user without administrative permissions logs on to the homepage of the [apptech Power CID Portal](https://powercid.apptech.de/). 

![Screenshot 2023-07-21 170358](https://github.com/appliedtechnologies/PowerCIDPortal/assets/65557623/11dd1318-4451-4228-a5e7-33f44e1b1173)

A notification text must then be entered before the request can be sent to the administrators.

![Screenshot 2023-07-21 154415](https://github.com/appliedtechnologies/PowerCIDPortal/assets/65557623/ef680c43-27e9-4818-a9f9-19f4aaa226df)

Subsequently, this request can be answered by an administrator. [The administrator will find the request in the "Admin consent request" page of the Enterprise applications within the Azure Active Directory](https://learn.microsoft.com/en-us/azure/active-directory/manage-apps/review-admin-consent-requests).  

![Screenshot 2023-07-21 155116](https://github.com/appliedtechnologies/PowerCIDPortal/assets/65557623/7057de1f-ea3b-408c-8e22-2e6bfd6f82f6)

After clicking on "Review permissions and consent", the administrator can grant the requested permissions.

![Screenshot 2023-07-21 155131](https://github.com/appliedtechnologies/PowerCIDPortal/assets/65557623/a8811942-5493-44a2-aa90-e780f294ee8e)

A separate pop-up opens for this.

![Screenshot 2023-07-21 155151](https://github.com/appliedtechnologies/PowerCIDPortal/assets/65557623/d3728b21-73b7-41eb-903c-3d0fc2009eb3)

The admin consent was successfully granted. Subsequently, the [owners should be configured](#ownership).

# Ownership
Owners can be assigned to an application within Azure Active Directory. [This is a standard feature of Azure Active Directory.](https://learn.microsoft.com/en-us/azure/active-directory/manage-apps/overview-assign-app-owners) The owner is allowed to assign roles to other users. In addition, the apptech Power CID Portal uses the ownership property to access further administrative configuration options, such as the allocation of the linked GitHub repository, within the portal. 

[Assigning owners to an application](https://learn.microsoft.com/en-us/azure/active-directory/manage-apps/assign-app-owners?pivots=portal) must be done by a user with appropriate administrative permissions within Azure Active Directory. In the Enterprise Application "at Power CID Portal", any number of users can be granted these privileges in the "Owners" tab. All owners automatically receive the "at Power CID Admin" role in the apptech Power CID Portal, with which all functions are accessible (see [Unilateral synchronization of ownership and administrator role](https://github.com/appliedtechnologies/PowerCIDPortal/wiki/Setup-and-maintenance-of-a-tenant/#unilateral-synchronization-of-ownership-and-administrator-role)).

![Screenshot 2023-07-24 111643](https://github.com/appliedtechnologies/PowerCIDPortal/assets/65557623/4845fdcd-0a16-4354-85b9-0af715b15f08)

## Unilateral synchronization of ownership and administrator role
All owners of the application in Azure Active Directory automatically receive the "at Power CID Admin" role in the apptech Power CID Portal, with which all functions are accessible. If a user is no longer aowner, this role is automatically revoked. This synchronisation is triggered in two ways:
* Each time an administrator logs in
* Click on the button "Sync Admin Role" on the user page of the apptech Power CID Portal. 

![Screenshot 2023-07-24 155046](https://github.com/appliedtechnologies/PowerCIDPortal/assets/65557623/0d8c9088-f374-4eb0-99b5-f8c9e145453a)

If, during a user's login, the portal detects that a synchronisation is pending for the user because the user's owner status has recently changed (see [Ownership](https://github.com/appliedtechnologies/PowerCIDPortal/wiki/Setup-and-maintenance-of-a-tenant/#ownership)), the user is notified of this with a pop-up. This pop-up exists in two versions: 

After a user has been added as owner, it is sufficient for the user to log in again to complete the synchronisation. 

![Screenshot 2023-07-24 143655](https://github.com/appliedtechnologies/PowerCIDPortal/assets/65557623/fa2646af-c011-48a5-a16d-cbfbdf680a8e)

If a user has been removed as owner, he/she can only use the apptech Power CID Portal again if a remaining administrator has triggered a synchronisation (login of an administrator or button in the user overview, see above).

![Screenshot 2023-07-24 142657](https://github.com/appliedtechnologies/PowerCIDPortal/assets/65557623/8b661a4a-a8a4-4c47-bf64-a60da7ed8f3c)

Manual assignment of the user role "at Power CID Admin" is not possible via the user administration integrated in the apptech Power CID Portal. If a user is to be assigned this role, it is mandatory that this user be stored as the owner of the application in the Azure Active Directory (see  [Ownership](https://github.com/appliedtechnologies/PowerCIDPortal/wiki/Setup-and-maintenance-of-a-tenant/#ownership)).