## Auth
Each user account should belong to an organization

* **Users should be able to log in**
  * Endpoint
  * View
* **Users should bea ble to change their password**
  * To start, there won't be a signup page, so we'll be sending them a temporary password and asking them to change it
  * Endpoint
  * View


## Account management
* **We should be able to create and edit accounts**
  * To start, users won't be able to make their own accounts, we'll make accounts for them.
  * Accounts should have the following:
    * Email
    * Name (first / last all as one string)
    * Organization ID
    * Password hash
* **We should be able to create and edit organizations**
  * In the future we'll have RBAC, so we want to start tying everything to organizations from the start
  * Organizations should have the following:
    * Name

## Updates and Milestones
We'll handle editing updates, team members, and milestones through an admin dashboard.

* **We should be able to create and edit team members**
  * Team members should have:
    * First Name
    * Last Name
    * Organization ID ("Team member" is the relationship between a developer and an organization)
    * Cost per month
* **We should be able to create and edit standup updates**
 * Updates should have:
    * Team member ID
    * Organization ID
    * Date (This shouldn't be auto generated, but explicitly set when creating the update)
    * Update text
    * Milestone ID
* **We should be able to create and edit standup summaries**
  * Standup summaries should have:
    * Organization ID
    * Date
    * Summary text
* **We should be able to create and edit milestones**
  * Milestones should have:
    * Organization ID
    * Name
    * Percent complete
    * Date started
    * Due date


1. Each day should show the update summary, and the updates for each team member. The summary should be emphasized.
2. The list should be paginated, showing updates for the last 30 days
3. The list should be in reverse-chronological order

## Users should be able to see a list of milestones for the organization
Milestones should have an order, that we can set. They should be shown in that order.

## Users should be able to see completion percentage for each milestone
Milestones at 100% should have some special styling

## Users should be able to see total cost of each miletsone so far
We'll tie each standup update to a milestone, and use the number of days a team member had updates for a milestone to calculate total cost.