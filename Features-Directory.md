# Client
## Components
> [wdcc-clubs-mem-checker](https://github.com/UoaWDCC/wdcc-clubs-mem-checker)/[client](https://github.com/UoaWDCC/wdcc-clubs-mem-checker/tree/main/client)/[src](https://github.com/UoaWDCC/wdcc-clubs-mem-checker/tree/main/client/src)/[components](https://github.com/UoaWDCC/wdcc-clubs-mem-checker/tree/main/client/src/components)

- ### Example
    > /[example](https://github.com/UoaWDCC/wdcc-clubs-mem-checker/tree/main/client/src/components/example)
    
    General overview of what the component does and any key things to point out

# Server

We use [redocly](https://app.redocly.com/org/wdcc-membership-checker/definition/28470/version/1) to document the api. Edit the `/api/openapi.yaml` to change the documentation of the api, consider installing the [Redocly Visual Studio Code extension](https://marketplace.visualstudio.com/items?itemName=Redocly.openapi-vs-code). Read about redocly and how to define the api [here](https://redocly.com/docs/resources/learning-openapi/).

## Routers
### /example/endpoint

## Prisma Schema
- Database URL is stored in the environment variable `DATABASE_URL`. 
- Generate the schema with `yarn prisma generate`
- Push the schema to the database with `yarn prisma db push`

#### Models

- User model stores user's Google access token, other information from Google, and a list of organisations they are in. 
- Organisations (clubs) store a name, an optional acronym, a list of users (with a UsersInOrganisations bridging table for a many-to-many relationship) and a list of pages. 
- Pages store the organisation they are in, a sheet link, a website link, styling information and a list of columns
- Columns store the original name of the column, and the name they are mapped to



### --> Next
Take a look at the project [conventions](https://github.com/UoaWDCC/wdcc-clubs-mem-checker/wiki/Conventions).
