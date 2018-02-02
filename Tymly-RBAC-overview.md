__The core Tymly package ships with built-in [Role-Based Access Control (RBAC)](https://en.wikipedia.org/wiki/Role-based_access_control) (via the [core RBAC service](https://github.com/wmfs/tymly/tree/master/packages/tymly/lib/plugin/components/services/rbac)). Within Tymly, RBAC is used predominantly to limit user-access to state machines.__

## Concepts

_Tymly uses standard RBAC concepts..._

### Role

A `Role` is nothing more than a unique name (and other metadata such as label, description etc.) which zero-or-more related `Permissions` can be associated.

__Example Roles__

| Role Name                | Label                  | Description |
| -------------------------| ---------------------- | ----------- |
| `ceo`                      | Chief Executive Officer | Top of the tree!    |
| `tymlyHr.manger`           | HR Manager              | For the person in charge of the Human Resources department.|
| `tymlyHr.teamLeader`       | HR Team Leader          | For people in the HR department with a team to call thier own.|

Internally, Tymly persists roles via its usual storage service - as such, organizations are free to create/maintain their roles to best suit their circumstances...

#### Template Roles

That said, it's possible to bundle pre-canned roles within a blueprint. While designing a blueprint, it may become evident that there are natural/common roles that an organisation might like to adopt to sensibly structure access to its forms/state machines - this is where Template Roles are useful.

``` bash
 /tymly-hr-blueprint
  /template-roles
    /manager.json
    /team-leader.json
  blueprint.json
```

Here we can see the `tymly-hr-blueprint` contains two template role files - relating to the last two rows in the previous table. 

* To better avoid name conflicts, Tymly will prefix a template role with the blueprint's namespace, and a `.` character.... hence the role names `tymlyHr.manger` and `tymlyHr.teamLeader`.
* Naming template roles like this allows multiple blueprints that share a namespace to supply common template roles.

