# Permissions

## Importing data
* Import ESDAT
* Import using local file
* Import using http
* Import using ftp
* Import using network file

## Importer & Default values
* Run CV importer
* Set import default values
* Create instance for new data
* Set new data to be null
* Throw exception for new data
* Receive warning for new data

## Messages & Logging
* See info messages
* See warning messages
* See error messages

# Roles
A role is a collection of permissions, and possibly other roles. Each role is granted access to certain resources.

* Anonymous
* Authenticated
* Developer
* Administrator

# Groups
A group is a collection of users, and possibly other groups. Each group is granted access to certain resources.

* Management
* Partners
* Administrative
* Technical

#User permissions
The functionality to grant permissions to individual users should be available, but scarcely used. This functionality would provide flexibility at the expense of complexity with regards to permissions management.

# References

* Roles Versus Groups: http://profsandhu.com/workshop/role-group.pdf
* From RBAC to ABAC: Get There Through Groups: https://www.radiantlogic.com/2014/02/20/rbac-abac-get-groups/