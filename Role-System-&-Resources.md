This section contains information about the role system and some of its implementation aspects. It also contains documentation for the currently implemented roles and the levels of authorization they offer.

## Implementation

The role system consists of roles, actions, and resources. **Roles** are divided into the three main categories:

1. **User role**
    * Defines authorization over the resources that the user owns.
2. **Admin role**
    * A user who is an admin (`admin` column set to `true` in the `users` table) is authorized to fully manipulate all resources in the application.
3. **Organization roles**
    * Define authorization over the resources in the organization.
    * Currently, these three roles are implemented: regular, maintainer, and owner. The regular is the role with the least privileges and the owner with the most.

Each role describes a different level of authorization over the different **actions** on the **resources**. An action is a back-end representation of the particular endpoint(s). One action will mostly represent a single endpoint, but there can be a situation where it would be convenient to represent multiple endpoints by a single action. An example is when multiple endpoints share the same authorization logic.

The authorization is enabled by the [Bodyguard](https://github.com/schrockwell/bodyguard) package. It uses policies which are a set of rules for the authorization implemented using functions and pattern matching. You can read more about adding a new policy implementation in the [Bodyguard Policies docs](https://github.com/schrockwell/bodyguard).

## Roles Overview

You can use the tables below as a cheat sheet for the currently implemented authorization when adding a new policy or integrating the application using its REST API. Each resource in the application has its own separate table. The policies are almost always defined in the current user's context, i.e., the authenticated user with the valid Bearer token. The policy is a representation of who can perform (user) the given action.

`Note:` Update the tables accordingly when a new implementation/role/action is added or changed.

Dictionary:

* executive – a user with the `owner` or `maintainer` roles in the organization.

`Prefix: /api/v1`

### Computations

| Endpoint                                                                | Action                | Policy                                                                                                                                   |
|-------------------------------------------------------------------------|-----------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| `GET /computations/{id}`                                                | `read`                | The user is either the creator of the computation or it is shared withing an organization the user is part of and has at least one role. |
| `POST /computations`                                                    | `create`              | All users can create a computation.                                                                                                      |
| `PATCH /computations/{id}`                                              | `update`              | Same as `read`.                                                                                                                          |
| `DELETE /computations/{id}`                                             | `delete`              | Only the creator can delete the computation.                                                                                             |
| `GET /organizations/{organization_id}/computations`                     | `organization_list`   | All users in the organization with at least one role.                                                                                    |
| `POST /organizations/{organization_id}/computations/{computation_id}`   | `organization_create` | The user is creator of the computation and is part of the organization with at least one role.                                           |
| `DELETE /organizations/{organization_id}/computations/{computation_id}` | `organization_delete` | The user is the creator or has an executive role in the organization.                                                                    |
| `GET /users/{creator_id}/computations`                                  | `list`                | The list of computations of the given creator.                                                                                           |

### Evaluators

| Endpoint                  | Action   | Policy      |
|---------------------------|----------|-------------|
| `GET /evaluators`         | `list`   | All users.  |
| `GET /evaluators/{id}`    | `read`   | All users.  |
| `POST /evaluators`        | `create` | Only admin. |
| `PATCH /evaluators/{id}`  | `update` | Only admin. |
| `DELETE /evaluators/{id}` | `delete` | Only admin. |

### FieldSchemas

| Endpoint                     | Action   | Policy      |
|------------------------------|----------|-------------|
| `GET /field-schemas`         | `list`   | All users.  |
| `GET /field-schemas/{id}`    | `read`   | All users.  |
| `POST /field-schemas`        | `create` | Only admin. |
| `PATCH /field-schemas/{id}`  | `update` | Only admin. |
| `DELETE /field-schemas/{id}` | `delete` | Only admin. |

### Formulas

| Endpoint | Action | Policy                                            |
|----------|--------|---------------------------------------------------|
| `*`      | `*`    | All users that can `read` the linked computation. |

### Inputs

| Endpoint | Action | Policy                                            |
|----------|--------|---------------------------------------------------|
| `*`      | `*`    | All users that can `read` the linked computation. |

### Memberships

| Endpoint                                                  | Action   | Policy                                                                                                                                                                 |
|-----------------------------------------------------------|----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `GET /organizations/{organization_id}/users`              | `list`   | The user is part of the organization and has at least one role in it.                                                                                                  |
| `POST /organizations/{organization_id}/users/{user_id}`   | `create` | Executive only.                                                                                                                                                        |
| `DELETE /organizations/{organization_id}/users/{user_id}` | `delete` | It is the current users’ membership or they have a higher privileges role than the user of the membership (e.g., regular can’t delete a membership of the maintainer). |

### Organizations

| Endpoint                     | Action   | Policy                                                                |
|------------------------------|----------|-----------------------------------------------------------------------|
| `GET /organizations`         | `list`   | Only admin.                                                           |
| `GET /organizations/{id}`    | `read`   | The user is part of the organization and has at least one role in it. |
| `POST /organizations`        | `create` | All users.                                                            |
| `PATCH /organizations/{id}`  | `update` | Only executive.                                                       |
| `DELETE /organizations/{id}` | `delete` | Only owner.                                                           |
### Roles

| Endpoint | Action | Policy                                                                                      |
|----------|--------|---------------------------------------------------------------------------------------------|
| `*`      | `*`    | The owner can manipulate all roles and the maintainer can manipulate only the regular role. |

### Outputs

| Endpoint | Action | Policy                                            |
|----------|--------|---------------------------------------------------|
| `*`      | `*`    | All users that can `read` the linked computation. |

### Users

| Endpoint                        | Action          | Policy                                                                                                                                                          |
|---------------------------------|-----------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `GET /users`                    | `list`          | Only admin.                                                                                                                                                     |
| `GET /users/{id}`               | `read`          | Only if the read user is the current user or the current user is a colleague with the read user (i.e., they are both part of at least one common organization). |
| `PATCH /users/{id}`             | `update`        | Only if the read user is the current user.                                                                                                                      |
| `PATCH /users/{id}`             | `update_admin`  | This action is applied when the admin attribute is being changed. Only an admin is authorized to do so.                                                         |
| `DELETE /users/{id}`            | `delete`        | Same as `update`.                                                                                                                                               |
| `GET /users/{id}/organizations` | `organizations` | Same as `update`.                                                                                                                                               |