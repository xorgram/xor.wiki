To get your Xor configured, you need to have the following:

- [App credentials](#app-credentials)
- [Account string session](#account-session-string)
- [Database credentials (optional)](#database-credentials)

## App credentials

1. Login to [my.telegram.org/apps](https://my.telegram.org/apps).
2. Create your app.
3. Save your app’s ID and hash.

## Account string session

Here are several ways to get a string session for your account:

1. [xorgram/session](https://github.com/xorgram/session)
2. [repl.it](https://replit.com/@roj1512/TelethonStringSession)
3. [ssg.roj.im](https://ssg.roj.im)
4. [`npx tgsession`](https://github.com/Gowtham2003/tgsession)

## Database credentials

Xor requires a Postgres database. One can obtain a free Postgres database from -
- [supabase.io](https://supabase.io)
- [elephantsql.com](https://elephantsql.com)


_A detailed tutorial is to be added soon_
<!-- - [bit.io](https://bit.io) -->

NOTES: 
- Filling database value isn't a must. Xor by default doesn't use the database in its core plugins. One might need a database for external plugins. 
- It is recommended to choose the database location/region near your server region.
- Heroku users don't need this step.