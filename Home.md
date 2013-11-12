Welcome to the rice-elections wiki! Below you will find instructions and resources for developing on the application.

Local Development Environment
-----------------------------
In order to set up a local development environment, you need the following:
* [Python](http://www.python.org/getit/)
* [Google App Engine for Python SDK](https://developers.google.com/appengine/downloads)
* [A Rice University NetID Account](http://it.rice.edu/accounts.aspx)

After pulling the source code for the application, create a file under the authentication folder called secretparams.py with the following content:

`COOKIE_KEY = "<secretstring>"`

Replace <secretstring> with the string located in Rice Apps resources for Rice Elections.
If you do not intend to deploy the application to the cloud, simply generate a random string in Python 

`import os`
`os.urandom(64).encode('hex')`

