---
description: Create a team, change its members and lead, or delete it.
---

# Create and Manage Teams

A team in Oobeya has members, a lead and a place in your organization. Once a team exists, you can give it a [Team Scorecard](https://docs.oobeya.io/team-health/team-scorecards).

{% embed url="https://youtu.be/juBojaKxgZg" %}

## Before You Start

* The levels of your organization, such as Team and Department, are defined in **Administration** > **Organizational Chart**.
* The members have [profiles](https://docs.oobeya.io/scorecards/adding-a-profile) in Oobeya.

## Create a Team

1. Open **Team Health** and stay on the **Teams** tab.
2. Click **+ Team**.
3. Fill in the form and click **Add**.

<figure><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MGIlBSTjQtZxUoFwUx4%2Fuploads%2FiS9pwKezUVQ8JWGFg1QX%2Fth-new-team.png?alt=media&#x26;token=3d70c423-9703-49d2-bc94-57e739c86fa1" alt="Add a New Team"><figcaption><p>Add a New Team</p></figcaption></figure>

| Field                             | What to enter                                                                                                         |
| --------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| **Organization Level** (required) | The level of the unit, for example Team or Department.                                                                |
| **Unit Name** (required)          | The name of the team. Two units cannot have the same name.                                                            |
| **Short Name** (required)         | Up to three characters for the team's avatar. Oobeya fills it in from the name. You can change it now, but not later. |
| **Included Teams**                | Only for units above teams: the teams that belong to this unit.                                                       |
| **Upper Level Teams**             | The unit that this team belongs to.                                                                                   |
| **Unit Members**                  | The people in the team. **Add All** takes everyone in the list.                                                       |
| **Unit Lead(s)**                  | The people who lead the team.                                                                                         |

{% hint style="info" %}
**Someone is missing from the Unit Lead(s) list?** The list shows only people whose company role can lead that level. Give the person the right company role, or add the role to the level in **Administration** > **Organizational Chart**.
{% endhint %}

## Change a Team

Click the pencil icon in the **Action** column. The same form opens, and **Update** saves your changes. To change members and leads, you need the permission to manage members.

To change only the people, open the Team Scorecard and click **Members**. There you add and remove members and edit their tags.

## Delete a Team

Click the trash icon in the **Action** column and confirm.

{% hint style="warning" %}
Deleting a team also deletes its Team Scorecard setup. This cannot be undone. The people keep their profiles, and teams below a deleted unit stay in Oobeya without that unit above them.
{% endhint %}

## Who Can Do This

Administrators can create, change and delete every team. Team leads can change the teams they lead, but they cannot create new ones. What else you can do depends on [your role](https://docs.oobeya.io/administration/user-management-single-sign-on-auth-settings/understanding-roles-in-oobeya). An icon that is greyed out means that you do not have the permission.

## Create Teams with Your AI Assistant

You can also describe the team to your AI assistant through [Oobeya MCP](https://docs.oobeya.io/mcp/oobeya-mcp). It finds the existing profiles, shows a preview, and creates the team only when you say yes.

> Create the Fraud Detection Team under Engineering. Lead: Patrick Sullivan. Members: Sean Murphy, Victoria Grant, Logan Fisher.

## Next Step

[Set up the Team Scorecard](https://docs.oobeya.io/team-health/set-up-a-team-scorecard) of your new team.
