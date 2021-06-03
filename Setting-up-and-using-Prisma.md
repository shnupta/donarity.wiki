Make sure you have the latest version of the repo by pulling. Run `npm install` to install the new packages (Prisma and others).

Have a look at `prisma/schema.prisma`, this is where our models (users, accounts, posts, charities etc.) are defined.

Ensure you have your local Postgres database running and that inside your `.env` file you have the `DATABASE_DEV_URL` correctly set. It will be of the form `DATABASE_DEV_URL=postgres://YOUR-USERNAME:PASSWORD@127.0.0.1:5432/DATABASE-NAME?synchronize=true`. (The dev url is for your local database).

Next you will need to migrate your database to match the Prisma schema. This is if you have made a change to the schema. You do this with the following:

```
npx prisma migrate dev --name migration_name
```

where migration name is the name of your change. E.g. `--name add-bio-to-user`

Running this command, you may get a message saying that your database has drifted. If you are running this for the first time and you don't care about losing the data, press y to accept the changes and lose all of the data (at some point we might have a collection of importable mock data).

If you are just wishing to apply existing changes, perhaps from a git pull, just run:

```
npx prisma db push
```

After this your database should be ready to go. You can view the models using the Prisma Studio, you do this by running:
```
npx prisma studio
```

For deploying the migrations to the remote server you would do all the dev work locally as seen above so that your migration is created. Then change your schema to use `DATABASE_DEV_URL` and then run:

```
npx prisma migrate deploy
```