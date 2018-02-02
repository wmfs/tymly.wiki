__The core Tymly package ships with built-in [Role-Based Access Control (RBAC)](https://en.wikipedia.org/wiki/Role-based_access_control) (via the [core RBAC service](https://github.com/wmfs/tymly/tree/master/packages/tymly/lib/plugin/components/services/rbac)). Within Tymly, RBAC is used  predominantly to limit user-access to state machines.__

## Concepts

_Tymly uses RBAC standard concepts..._

### Role

A `Role` represents nothing more than a unique name (and other metadata such as label, description etc.) which zero-or-more related `Permissions` can be associated.

__Example Roles__

| Role Name                | Label                  | Description |
| -------------------------| ---------------------- | ----------- |
| `ceo`                      | Chief Executive Officer | Top of the tree!    |
| `tymlyHr.manger`           | HR Manager              | For the person in charge of the Human Resources department.|
| `tymlyHr.teamLeader`       | HR Team Leader          | For people in the HR department with a team to call thier own.|

Internally, Tymly persists roles via its usual storage service - as such, organizations are free to create/maintain their roles to best suit their circumstances...

#### Template Roles

That said, blueprints have the concept of `Template Roles`. When designing a blueprint, it may well be evident that there are natural/common roles that will interact with various parts of a blueprint in some way - this is where Template Roles are useful.

``` bash
 /tymly-hr-blueprint
  /template-roles
    /manager.json
    /team-leader.json
  blueprint.json
```

Here we can see the `tymly-hr-blueprint` contains two template roles - the last two rows in the previous table. The term 'template' here meaning they are supplied as suggested roles that the organization might like to use/adapt etc.

To avoid name conflicts, Tymly will prefix a template role with the blueprint's namespace, and a `.` character.... hence the role names `tymlyHr.manger` and `tymlyHr.teamLeader`.

