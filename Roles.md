The A2 module, provides a REST API with the routes to manage users, their roles and also check the authentication and authorization.

The module uses ACL (Access Control Lists - [node_acl](https://github.com/OptimalBits/node_acl)) for the roles administration. The roles have permissions over their resources (RESTful HTTP routes, e.g. ‘/users’) and the permissions are actions that can be performed by the given role over the resources (the HTTP request type, e.g. ‘GET’, ‘POST’, ‘PUT’, ‘DELETE’ or *).

The users with `admin` role can change the roles, resources and permissions. They can also add or remove a role from a specific user. Note that an admin user can remove the admin role from another user but it can’t remove the admin role from itself because there must always be at least one admin in the database.

![rolesview](https://cloud.githubusercontent.com/assets/5657407/10539400/a09d39d8-73ff-11e5-8213-3cdbf8851372.png)
