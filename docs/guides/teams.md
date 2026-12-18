# Teams

You do not have to manage your events all by yourself.
pretix allows you to invite colleagues, organize them into multiple teams, and grant or revoke their access settings and events.
This article tells you how to use the "Teams" settings page, [create teams](teams.md#creating-a-new-team), [send out team invitations](teams.md#inviting-someone-to-your-team), [accept an such an invitation](teams.md#accepting-an-invitation-to-a-team), and [requiring two-factor authentication](teams.md#requiring-two-factor-authentication-2fa).

## Prerequisites

Creating teams and managing permissions for them requires administrator access to an organizer account.
If you do not have access to an organizer account at all, then you are probably looking for the subsection on how to [accept an invitation to a team](teams.md#accepting-an-invitation-to-a-team).

## How to

![Page titled 'Teams', listing a team called 'Administrators' and showing buttons for creating, editing and viewing teams.](../assets/screens/teams/teams.en.png "Teams screenshot")

Navigate to :navpath:Your organizer →  :fa3-users: Teams:.
This page will list all teams that are associated with your organizer account.
If you have not made any changes here, the list will contain a single entry named "Administrators" which contains you and has all possible permissions.
You can view the list of members and API tokens of a team by clicking the :btn-icon:fa3-list:: button next to it.
You can view the settings and permissions by clicking the :btn-icon:fa3-edit:: button.

### Creating a new team

![Page titled 'Create a new team', with a name input, the option to require 2FA as well as several organizer and event permission settings.](../assets/screens/teams/create-team.en.png "Create a new team screenshot")

Having navigated to :navpath:Your organizer → :fa3-users: Teams:, click the :btn-icon:fa3-plus: Create a new team: button in order to create a new team.

What you name your new team and which permissions you grant it is up to you.
For example, you could name your team "Staff" to distinguish it from the administrators.
If you want to give your team access to all organizer-level permissions, then, under the "Organizer permissions" heading, check the box next to "All organizer permissions".
If you want to give your team only some of those permissions, leave the box unchecked. 

In the settings box right below you can choose granular permissions for various aspects of the organizer account. 
For instance, you could set "Events" to "Access existing and create new events", "Gift cards" to "View and change", and "Customers" to "View and change".

The option "Settings" in this box applies to all settings which are nested under :navpath:Your organizer: and which are not controlled by any of the other options on this page.
If the URL of the settings page for which you want to grant or revoke permissions includes `/control/organizer/`, then it is controlled by this option.
Again, this only applies to settings which are not controlled by any of the other checkboxes under "Organizer permissions".

The following section, "Event permissions", allows you to either give this team access to all events or limit access to specific events.
If you check the "All events (including newly created ones)" box, your team can access all of your existing events as well as any new events that are created.
If you uncheck the box, you can select specific existing events you want your team to have access to.

If you check the next box, "All event permissions", your team can change every option in the events you selected beforehand.
If you leave the box unchecked, you can specify which event settings your team can only view, or both view and change.

The "General settings" option under "Event permissions" applies to all settings which are nested under :navpath:Your event: and which are not controlled by any of the other options on this page.
Among other things, it applies to plugin settings.
If the URL of the settings page for which you want to grant or revoke permissions includes `/control/event/`, then it is controlled by this option.
Again, this only applies to settings which are not controlled by any of the other checkboxes under "Event permissions".
It also applies only to events you checked under "Limit to events", or to all events if you checked "All events (including newly created ones)".

If you need to grant different permissions for other events, you need to create an additional team and use it to grant permissions for the other event.

Again, the name and exact permissions you grant depend on your individual use case.
You can always change these settings later, but you can prevent future problems and confusion by finalizing these choices before inviting anyone to the team.
Clicking the :btn:Save: button creates the team and takes you to an overview of its members.

!!! Note
    If a user does not have permission for one area of the system, they can still view some of the data of that area if it connects to other areas.
    For example, a user with access to orders can see the gift card created or used in a specific order.
    This is still true if that user does not have permission for gift cards.
### Inviting someone to your team

![Page titled 'Team: Staff', listing three members, one of them has a mail icon next to their email address.](../assets/screens/teams/team-invite.en.png "Team: Staff screenshot")

Navigate to :navpath:Your organizer → :fa3-users: Teams: and select the team for which you want to send out an invitation.
You can invite someone to your team by entering their email address into the field at the bottom of the list of team members and clicking the :btn-icon:fa3-plus: Add: button.
If the person you added already has a pretix account using that same email address, they will be granted access to this organizer account instantly.
They will not be notified by the system, so you should let them know that they have been granted access.
The person will appear in the list with either a gray or a green :fa3-shield: symbol next to them, indicating whether or not they have enabled [two-factor authentication](teams.md#requiring-two-factor-authentication-2fa).

If the person you added does not yet have a pretix account, they will receive an email invitation to create one.
They will appear in the list with a :fa3-envelope-o: symbol for their status as "invited, pending response" and a :btn-icon:fa3-rotate-right:: button for resending the invitation email.

!!! Note
    This page also lets you add an API token that will grant access to the pretix API using the same level of permissions as the team members.
    For more information on API tokens, see our [API documentation](https://docs.pretix.eu/en/latest/api/tokenauth.html).

### Accepting an invitation to a team

![Email titled 'pretix account invitation', specifying the organizer Tutorial Ltd. and the team Staff, displaying a link for joining that team.](../assets/screens/teams/account-invitation.png "pretix account invitation screenshot")

If you have been invited to a team and you do not have a personal pretix account yet, you will receive an email that looks similar to the one in the screenshot above.
Clicking the link in that email takes you to a dialog where you can create an account by entering a password and clicking the :btn:Register: button.
Once you have done so, you will land on the dashboard displaying a notification saying "Welcome to pretix! You are now part of the team 'Staff'."
You will now have access to the organizer account and associated events as specified by the person inviting you.

![Page titled 'Accept an invitation' with inputs for email address and password as well as buttons for logging in or registering.](../assets/screens/teams/accept-invitation.png "pretix accept an invitation screenshot")

If you have been invited to a team and you already have a personal pretix account, you can log in to pretix.
You will now have access to the organizer account and associated events as specified by the person who invited you.

### Requiring two-factor authentication (2FA)

You can require all members of a team to use two-factor authentication (2FA).
In order to do so, create or edit the team.
Check the box next to "Require all members of this team to use two-factor authentication".
This setting may take a few minutes to take effect.

When a member of that team who has not enabled 2FA next logs in, they will be redirected to the page titled "Two-factor authentication".
They cannot leave that page until they enable 2FA (and add a device if necessary), or leave the team in question.

In order to learn more about the advantages of 2FA and how to set it up for your pretix user account, read our article on [Two-factor authentication](two-factor-authentication.md).

### Setting up 2FA as required

If pretix takes you directly to the page titled "Two-factor authentication" and you open any other page in pretix, then the person managing your team has [required 2FA](#requiring-two-factor-authentication-2fa) for your team.
In order to set up 2FA for your account, read our article on [Two-factor authentication](two-factor-authentication.md).
