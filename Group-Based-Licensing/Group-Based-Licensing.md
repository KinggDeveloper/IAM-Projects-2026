# Lab 6: Group Based Licensing

## Business Scenario

JPL has 187 users, and Entra ID P2 and ID Governance must cover the right people for PIM, access reviews and lifecycle automation. Daniel Wilson joins IT, and today someone must remember to assign his license. Craig Williams asks that licenses stop being assigned to each separate user.

The engineer is tasked to build P2 and ID Governance license groups and assign the licenses.

## Overview

In this lab I:

- Confirmed the test user and set his usage location
- Built two security groups, one for Entra ID P2 and one for Entra ID Governance
- Assigned a license to each group from the Microsoft 365 admin center
- Proved the license follows group membership by adding and then removing the user
- Tested nested groups to see whether licenses pass down to them

**Tools used:** Microsoft Entra admin center, Microsoft 365 admin center

## What I Learned

- **License the group, not the person.** Membership grants and removes the license automatically, so there are no tickets and no forgotten removals.
- **Assign direct members only.** Nested groups don't pass licenses down, so license the group that holds the users directly.
- **Seats are a hard limit.** Members can't outnumber licenses, and extra members show up as a "Buy more licenses to assign to this group" error when assigning licenses to a group.
- **Add-ons need their base license.** ID Governance needs P2 on the same user.
- **Errors appear in the background.** Check the group's Licenses page to find them, or look in the Microsoft 365 license page.

## Walkthrough

### 1. Pick the test user

I used Daniel Wilson (Sr IT Staff), the person in the lab's example. I opened him under **Users** and confirmed he is synced from on-premises.

![Daniel Wilson's user profile showing on-premises sync enabled](images/group-based-licensing/step-01.png)

Next I set his **Usage location** (Edit properties > Settings), in this case United States. Group licensing falls back to the tenant's location when a user has none, and it never changes a value that's already set. Setting it myself means it can't cause a surprise.

User location matters. Make sure users have their usage location set (otherwise they inherit the tenant default), because some services aren't available everywhere.

![Usage location set to United States in Daniel Wilson's settings](images/group-based-licensing/step-02.png)

### 2. Build the two license groups and assign Daniel Wilson

Go to **Groups > New group** and make two groups with these settings:

| Setting | Group-JPL-P2 | Group-JPL-ID |
|---|---|---|
| Type | Security | Security |
| Membership | Assigned | Assigned |
| Owner | Jamarius Coleman | Jamarius Coleman |
| Description | Entra ID P2 license holders | Entra ID Governance add-on holders |

I added Daniel Wilson to both groups. Governance is an add-on that needs P2 on the same person, so he must be in both.

**Group-JPL-P2: add members and owner**

![Adding Daniel Wilson as a member of Group-JPL-P2](images/group-based-licensing/step-03.png)

![Adding Jamarius Coleman as owner of Group-JPL-P2](images/group-based-licensing/step-04.png)

**Group-JPL-ID: add owner and members**

![Adding Jamarius Coleman as owner of Group-JPL-ID](images/group-based-licensing/step-05.png)

![Adding Daniel Wilson as a member of Group-JPL-ID](images/group-based-licensing/step-06.png)

![Group-JPL-ID settings with one owner and one member selected, ready to create](images/group-based-licensing/step-07.png)

#### Keep "Entra roles can be assigned to the group" turned off

- **Separation of duties (least privilege):** Licensing groups are designed to grant broad software access (like Microsoft 365 E3 or Copilot) to large populations of standard users. Role-assignable groups are built specifically to delegate high-privilege administrative permissions (like User Administrator or Global Administrator). Mixing them creates a massive blast radius if someone accidentally assigns a role to a group meant for hundreds of regular employees.
- **You lose dynamic membership:** If you turn role assignment on, Microsoft forces the group's membership type to Assigned. You cannot use dynamic user rules (like automatically licensing anyone where `Department -eq "Sales"`), which defeats the biggest automation benefit of group-based licensing.

### 3. Assign the licenses to the groups

You have to go to the Microsoft 365 admin center to assign licenses to groups. There you can also see whether you have enough licenses available for each user in the group.

I had to remove my P2 license from Jamarius Coleman because there is only one to go around.

**Group-JPL-ID gets the Entra ID Governance add-on**

![Microsoft 365 admin center, Group-JPL-ID, Licenses and apps with the Governance add-on selected](images/group-based-licensing/step-08.png)

![Entra admin center showing the Governance add-on active on Group-JPL-ID](images/group-based-licensing/step-09.png)

**Group-JPL-P2 gets Microsoft Entra ID P2**

![Microsoft 365 admin center, Group-JPL-P2, Licenses and apps with Entra ID P2 selected](images/group-based-licensing/step-10.png)

![Entra admin center showing Entra ID P2 active on Group-JPL-P2](images/group-based-licensing/step-11.png)

**Checking seat availability**

The Entra ID P2 license page shows 1 of 1 seats assigned, held by Jamarius Coleman.

![Microsoft Entra ID P2 license page showing 1/1 assigned to Jamarius Coleman](images/group-based-licensing/step-12.png)

### 4. Prove the license is assigned, then remove the user from both groups

First I proved the license reached Daniel through group membership. His Licenses page shows both products with the assignment path **Inherited**, from Group-JPL-P2 and Group-JPL-ID.

![Daniel Wilson's Licenses page showing P2 and Governance inherited from the two groups](images/group-based-licensing/step-13.png)

Then I removed Daniel from both groups to show the licenses get unassigned.

![Removing Daniel Wilson from Group-JPL-ID](images/group-based-licensing/step-14.png)

![Removing Daniel Wilson from Group-JPL-P2](images/group-based-licensing/step-15.png)

Result: Daniel's Licenses page now shows "No license assignments found."

![Daniel Wilson's Licenses page with no license assignments](images/group-based-licensing/step-16.png)

### 5. Nested group test

I removed the ID Governance license from Group-JPL-ID and assigned it to the **All IT Staff** group instead. The portal gives an alert that there are not enough licenses for the number of users in the group.

The license will be assigned to the group if you add it. But even if there were enough licenses for each user, groups and users nested within a group will not receive the license. Microsoft says group licensing supports direct group assignment only, so members of nested groups won't inherit the licenses. A user like Craig Williams will not get the license.

![Microsoft 365 admin center showing the "not enough licenses for all members" warning on All IT Staff](images/group-based-licensing/step-17.png)

![Entra admin center showing the Governance add-on active on the All IT Staff group](images/group-based-licensing/step-18.png)

Nested groups checked, with no licenses assigned:

![IT Helpdesk group Licenses page with no license assignments](images/group-based-licensing/step-19.png)

![Sr IT Staff group overview with 3 direct members](images/group-based-licensing/step-20.png)

![Craig Williams' Licenses page with no license assignments](images/group-based-licensing/step-21.png)

## Things to Remember

- **No nested groups:** Microsoft says group licensing supports direct group assignment only, so members of nested groups won't inherit the licenses.
- **One license per user:** I have one P2 license and one ID Governance license. Jamarius Coleman was holding the only P2 license, so I had to reassign it to the group. If I hadn't, Daniel wouldn't have the access and permissions the license provides.

## How I Left the Lab / Clean Up

I removed Daniel from the groups and added Jamarius in his place for now.

