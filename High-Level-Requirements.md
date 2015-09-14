![](https://cloud.githubusercontent.com/assets/1865099/9855968/9da3355e-5ac6-11e5-9fcf-ac3c6a3fb18c.png)

## Auth
Each user account should belong to an organization

* **Users should be able to log in**
  * Endpoint
  * Login modal
* **Users should be able to change their password**
  * To start, there won't be a signup page, so we'll be sending them a temporary password and asking them to change it
  * Endpoint
  * Change password modal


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
    * Ordinal value (just for ordering on the front-end)
* **Users should be able to see a list of milestones for the organization**
* **Users should be able to see a list of standup summaries by day**
* **Users should be able to see a list of standup updates by day**