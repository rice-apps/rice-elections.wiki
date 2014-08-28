Since there is no registration / account management system implemented in Rice Elections  _(Hint: Here's a pretty cool project)_, all admin accounts have to be manually created and deleted.

**This page shows how to manage organizations and admin accounts.**

In order to carry out any of the steps in this page, please log in to the remote shell api using [these instructions](Setting-Up-Development-Environment).

## Creating an Organization
In order to create an organization, simply create an Organizations object and save it.
```
s~olwection> from models import models
s~olwection> new_org = models.Organization(name="New Organization")
s~olwection> new_org.put()
```