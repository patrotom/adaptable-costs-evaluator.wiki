This section contains information about the role system and some of its implementation aspects. It also contains documentation for the currently implemented roles and the levels of authorization they offer.

## Implementation

The role system consists of roles, actions, and resources. **Roles** are divided into the three main categories:

1. **User role**
    * Defines authorization over the resources that the user owns.
2. **Admin role**
    * A user who is an admin (`admin` column set to `true` in the `users` table) is authorized to fully manipulate all resources in the application.
3. **Organization roles**
    * Define authorization over the resources in the organization.
    * Currently, these three roles are implemented: regular, maintainer, and owner.

Each role describes a different level of authorization over the different **actions** on the **resources**. An action is a back-end representation of the particular endpoint(s). One action will mostly represent a single endpoint, but there can be a situation where it would be convenient to represent multiple endpoints by a single action. An example can be a situation where multiple endpoints share the same authorization logic.

The authorization is enabled by the [Bodyguard](https://github.com/schrockwell/bodyguard) package. It uses policies which are a set of rules for the authorization implemented using functions and pattern matching. You can read more about how to add a new policy implementation in the [Bodyguard Policies docs](https://github.com/schrockwell/bodyguard).

## Roles Overview

You can use the tables below as a cheat sheet for the currently implemented authorization when adding a new policy or integrating the application using its REST API. Each resource in the application has its own separate table. The policies are almost always defined in the current user's context, i.e., the authenticated user with the valid Bearer token.

`Note:` Update the tables accordingly when a new implementation/role/action is added or changed.

Dictionary:

* executive – a user with the `owner` or `maintainer` roles in the organization.

### Computations

|                                    Endpoint                                    |        Action       |                                                                  Policy                                                                  |
|:------------------------------------------------------------------------------:|:-------------------:|:----------------------------------------------------------------------------------------------------------------------------------------:|
| `GET /api/v1/computations/{id}`                                                | read                | The user is either the creator of the computation or it is shared withing an organization the user is part of and has at least one role. |
| `POST /api/v1/computations`                                                    | create              | All users can create a computation.                                                                                                      |
| `PATCH /api/v1/computations/{id}`                                              | update              | Same as `read`.                                                                                                                          |
| `DELETE /api/v1/computations/{id}`                                             | delete              | Only the creator can delete the computation.                                                                                             |
| `GET /api/v1/organizations/{organization_id}/computations`                     | organization_list   | All users in the organization with at least one role.                                                                                    |
| `POST /api/v1/organizations/{organization_id}/computations/{computation_id}`   | organization_create | The user is creator of the computation and is part of the organization with at least one role.                                           |
| `DELETE /api/v1/organizations/{organization_id}/computations/{computation_id}` | organization_delete | The user is the creator or has an executive role in the organization.                                                                    |
| `GET /api/v1/users/{creator_id}/computations`                                  | list                | The list of computations of the given creator.                                                                                           |

### Evaluators

|             Endpoint             | Action |    Policy   |
|:--------------------------------:|:------:|:-----------:|
| `GET /api/v1/evaluators`         | list   | All users.  |
| `GET /api/v1/evaluators/{id}`    | read   | All users.  |
| `POST /api/v1/evaluators`        | create | Only admin. |
| `PATCH /api/v1/evaluators/{id}`  | update | Only admin. |
| `DELETE /api/v1/evaluators/{id}` | delete | Only admin. |