# Lab 02b - Manage Governance via Azure Policy

**Certification:** AZ-104  
**Module:** [Lab 02b - Manage Governance via Azure Policy](https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/Instructions/Labs/LAB_02b-Manage_Governance_via_Azure_Policy.html)  
**Date completed:** 2026-12-08  

## Scenario

> In order to manage the Azure resources more easily, the company wants to use resource tags and wants to implement policies that require those tags.


## What I Did

The easiest way is to manually assign tags when creating a resoucre, for example this resoucre group:

![](./screenshots/resource_group_with_tags.jpg)


I created a policy assignment that requires new resources in the resource group to have this specific tag:

![](./screenshots/require_tag_policy.jpg)

And trying to create a storage account without setting this tag produced this error:

![](./screenshots/validation_error_because_of_tag_policy.jpg)


Then I deleted this policy and created a new one that inherits the tag from the resource group to the resource:

![](./screenshots/inherit_tag_policy.jpg)

Now when I create a storage account and do not specify any tags, they are automatically created:

![](./screenshots/automatically_inherited_tag.jpg)

When the policy has an effect that does something like setting/inheriting tags, it needs a Managed Identity that has the Contributor role for the scope. This is done automatically, so don't be surprised when you see it in the IAM page of your resource group.

It's also good to know that in Azure you can list all resources that have a specific tag:

![](./screenshots/list_resources_with_tag.jpg)




## Gotchas & Learnings
    
- **Problem:** Deleting a policy assignment that uses a managed identity (like inheriting tags on resoucrces), does delete the managed identity, but the RBAC role assignment is not deleted automatically   
    **Fix:** Delete the role assignment manually to clean up. After the deletion of the managed identity, the role assignment reads "Unknown Identity", and can be deleted.  
    **Takeaway:** Sometimes Azure works in mysterious ways.

### Problem: no RBAC and Entra Roles

I try to follow best practices, even though my private Azure account does not run any production resources. One of the best practices is not to use the Global Admin account, the one that was used to create the Subscription. If the login gets leaked somehow, then some attacker has the full admin rights to do damage. Also If I'm not careful setting up the Roles, I could lock myself out of the admin role of this account.

Instead it is advised to use at least one more admin account, that is not Global Admin, for daily tasks. I have been doing this, but for labs about policy, RBAC, I have used this Global admin and forgot to delete the created management groups and security groups.

This time I wanted to give my daily admin account the necessary rights to do those but with an eye on the principle of least privilege. So I gave it the following roles:

- *Groups Administrator* at the scope of the Entra ID Tenant, so that I can delete security groups that I'm not an owner of,
- *Resource Policy Contributor* at the scope of the Subscription, so that I can set and assign policies
- *Management Group Contributor* at the scope of the Root Management group, so that I can see all management groups even the ones that another account has created, and so that I can delete them.

I'm using the basic tier of Entra ID so I just assigned those roles permanently, If I were to use a paid Entra P2 plan, I could use PIM and get those elevated roles for a time.
