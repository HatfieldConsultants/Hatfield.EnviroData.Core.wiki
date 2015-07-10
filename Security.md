# Roles
A role is a collection of permissions, and possibly other roles. Each role is granted access to certain resources.

Examples
* Authenticated User (Read)
* Developer (Read-Write)
* Administrator (Read-Write)

# Groups
A group is a collection of users, and possibly other groups. Each group is granted access to certain resources.

Examples
* Managers(Administrator, Developer, Authenticated User)
* Executives (Administrator, Authenticated User)

#Custom permissions
It should be discussed whether the system should allow certain permissions to be granted to individual users. This functionality would provide flexibility at the expense of complexity with regards to user management.

#Conclusion
Pending.

# References

* Roles Versus Groups: http://profsandhu.com/workshop/role-group.pdf
* From RBAC to ABAC: Get There Through Groups: https://www.radiantlogic.com/2014/02/20/rbac-abac-get-groups/