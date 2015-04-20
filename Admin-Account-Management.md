Since there is no registration / account management system implemented in Rice Elections  _(Hint: Here's a pretty cool project)_, all admin accounts have to be manually created and deleted.

**This page shows how to manage organizations and admin accounts.**

In order to carry out any of the steps in this page, please log in to the remote shell api using [these instructions](Setting-Up-Development-Environment).

## Creating an Organization
In order to create an organization, simply create an Organizations object and save it.
```python
s~owlection> from models import models
s~owlection> new_org = models.Organization(name="New Organization")
s~owlection> new_org.put()
```

## Adding admins
In order to add admins to an existing organization, simply gather the list of NetIDs of the new admins and the Organization object.
```python
s~owlection> from models import models
s~owlection> org = models.get_organization("New Organization")
s~owlection> net_ids = ["abc1", "abc2", "abc3"]    # New Admins
s~owlection> for net_id in net_ids: models.put_admin(models.get_voter(net_id, create=True), net_id+"@rice.edu", org)
```

## Removing admins
In order to remove admins from an existing organization, simply gather the list of NetIDs of the existing admins and the Organization object.
```python
s~owlection> from models import models
s~owlection> org = models.get_organization("New Organization")
s~owlection> voters = models.get_all_admins(org)
s~owlection> for voter in voters: models.remove_admin(voter, org)
```


## Viewing Organizations
To view which organizations have already been registered, access the database and print out their names.
```python
s~owlection> from models import models
s~owlection> orgs = models.Organization.all()
s~owlection> for org in orgs: print org.name
```
