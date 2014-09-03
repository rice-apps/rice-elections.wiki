Since there is no registration / account management system implemented in Rice Elections  _(Hint: Here's a pretty cool project)_, all admin accounts have to be manually created and deleted.

**This page shows how to manage organizations and admin accounts.**

In order to carry out any of the steps in this page, please log in to the remote shell api using [these instructions](Setting-Up-Development-Environment).

## Creating an Organization
In order to create an organization, simply create an Organizations object and save it.
```python
s~olwection> from models import models
s~olwection> new_org = models.Organization(name="New Organization")
s~olwection> new_org.put()
```

## Adding admins
In order to add admins to an existing organization, simply gather the list of NetIDs of the new admins and the Organization object.
```python
s~olwection> from models import models
s~olwection> org = models.get_organization("New Organization")
s~olwection> net_ids = ["abc1", "abc2", "abc3"]    # New Admins
s~olwection> for net_id in net_ids: models.put_admin(models.get_voter(net_id, create=True), net_id+"@rice.edu", org)
```

## Removing admins
In order to remove admins from an existing organization, simply gather the list of NetIDs of the existing admins and the Organization object.
```python
s~olwection> from models import models
s~olwection> org = models.get_organization("New Organization")
s~olwection> voters = models.get_all_admins(org)
s~olwection> for voter in voters: models.remove_admin(voter, org)
```
