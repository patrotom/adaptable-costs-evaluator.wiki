The example application setup can be created through the DB seeding located in the [seeds.exs](https://github.com/patrotom/adaptable-costs-evaluator/blob/master/priv/repo/seeds.exs) file. The DB seeding creates the following structure:

1. **User** with the admin role.
2. **Organization** where the user is the owner.
3. Different **FieldSchemas** for the inputs and outputs.
4. Record for the Simple **Evaluator**.
5. **Computation**, **Inputs**, **Outputs**, and **Formula** to calculate Body Mass Index (BMI).

The database seeding is automatically run when running the application, using Docker Compose, for the first time. If you wish to run the seeding manually, run the following command from the root of the project:

```shell
mix run priv/repo/seeds.exs
```