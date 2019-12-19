### Required Environment Variables
The following environment variables must be set in Heroku:

```bash
  - ENV # production
  - SESSION_SECRET # any text you choose
  - DATABASE_URL # should be added automatically by your Herkou Postgres database
  - PGDATABASE # database name. You can find this and the rest of the database connection info can come from [the DATABASE_URL](https://devcenter.heroku.com/changelog-items/438)
  - PGHOST # no port necessary
  - PGUSER
  - PGPASSWORD
  - WATSON_KEY # necessary for audio transcription
  - WATSON_URL
  - S3_BUCKET # set up an Amazon S3 account for storing audio
  - AWS_ACCESS_KEY_ID
  - AWS_SECRET_ACCESS_KEY
  - SESSION_SECRET # any string you like
```

### Staging and Production environment setup

#### Deploying Staging or Production for the First Time
- Create an app in Heroku
- In the "Deploy" menu of your Heroku app, Integrate your Github account with Heroku
- Choose bocoup/threeflows as your repo and the production branch as your branch to manually deploy
- Click the manual deploy button to get make the latest changes to `production` live on your app.
- Create a database for your app
  - In "Resources" select the "Heroku Postgres" add-on and provision a database. This will add "DATABASE_URL" to your env variable in Heroku
- Add all [the env variables you need](#required-environment-variables)
- Run all database migrations in the heroku console
  ```
  yarn db-migrate-up
  ```
- Create a super admin user
  ```
  yarn workspace server seed:super-admin email="" username="" password=""

#### Deploying Updates to staging

We currently have Github intergrated with Heroku, so merges into the `teacher-moments` branch will deploy automatically to our staging site, [https://teacher-moments-staging.herokuapp.com/](https://teacher-moments-staging.herokuapp.com/).

#### Deploying Updates to production
