## Project Setup

1. Install [Node.js](https://nodejs.org/en/download/) (version >=10.0.0).
1. Install `yarn` (version >=1.19.x):
  `npm install yarn@latest -g`
1. Install Dependencies:
  `yarn install`
1. Set up local database: [Local Database Setup](#local-database-setup)
1. Start the development server
    - This is the list of all environment variables that are are pre-populated in `config/dev`, need to be exported prior to running the Teacher Moments server:
      ```
      PGUSER=
      PGPASSWORD=
      PGDATABASE=
      PGHOST=
      PGPORT=

      export AWS_PROFILE=
      export S3_BUCKET=
      ```
    - If you are using Mac or Linux, export the required environment variables first:
      ```
      export $(cat config/dev)
      ```
    - And then run the dev server with:
      ```
      yarn dev
      ```
    - All at once:
      ```
      export $(cat config/dev); yarn dev
      ```
      ...You should see your local site at http://localhost:3000.

### Linting Code

This project uses [Eslint](https://eslint.org/) for linting. To catch syntax and style errors, run

`yarn lint`

This linting command also runs on Travis CI when you submit a PR.

### Local Database Setup

1. Export `config/dev`
    ```
    export $(cat config/dev);
    ```
    You may need to run:
    ```
    export PGUSER=`whoami`;
    ```

2. Install PostgreSQL (unless already installed)
    - Make sure that the Postgres version installed is 11.4
    - Mac:
      ```
      brew install postgres
      ```
    - Ubuntu (based on https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-18-04)
      ```
      sudo apt-get update && sudo apt-get install postgresql postgresql-contrib
      ```

3. Start PostgreSQL and make yourself a default database
    - Mac:
      ```
      brew services start postgresql
      createdb # creates a default database under your user name
      ```
    - Linux
      ```
      sudo su postgres
      createuser --interactive # enter your username and make yourself a super user
      su yourusername
      createdb # creates a default database under the current user
      ```
4. Initialize local database
    - The following  should be run with a `$PGUSER` & `$PGPASSWORD` for a super user who can create databases and roles (see step 1):
      ```
      yarn db-init-local
      ```
      This command creates a database called `teachermoments` and then sets up a role called tm and then creates all of the tables in `teachermoments`.

      To do this manually, create a database called `teachermoments`:
      ```
      createdb teachermoments
      ```
      Then create the role `tm` with a password `teachermoments`, then run:
      ```
      yarn db-migrate-up
      ```

### Creating Database Migrations

```
yarn create-migration <migration name>

# Example
yarn create-migration create-users-table
```

db-migrate tool will subsequently create a JS migration file that can be edited in the `migrations` folder.

### Applying Database Migrations

```
yarn db-migrate-up
```

This command can be customized with the following options: [https://db-migrate.readthedocs.io/en/latest/Getting%20Started/usage/#running-migrations]()

Example:
Passing a count: `npm run db-migrate-down -- -c 1`

### Reverting Database Migrations

```
yarn db-migrate-down
```

This command can be customized with the following options [https://db-migrate.readthedocs.io/en/latest/Getting%20Started/commands/#down]()

### Seeding a super_admin for local development

* In the terminal, start teacher moments with the correct env vars, db migrations and sql debugging enabled: 
  ```
  export $(cat config/dev); yarn db-migrate-up; SQL_DEBUG=1 yarn dev;
  ```
* Then create a super admin user with the following commnad. Put the super admin's account details in the double quotes before running.
  ```
  yarn workspace server seed:super-admin email="" username="" password=""
  ```