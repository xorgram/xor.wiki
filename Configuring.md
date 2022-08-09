To get your Xor configured, you need to have the following:

- [App credentials](#app-credentials)
- [Account string session](#account-session-string)
- [Database credentials (optional)](#database-credentials)

## App Credentials

1. Login to [my.telegram.org/apps](https://my.telegram.org/apps).
2. Create your app.
3. Save your app’s ID and hash.

## Account String Session

Here are several ways to get a string session for your account:

1. [xorgram/session](https://github.com/xorgram/session)
2. [repl.it](https://replit.com/@roj1512/TelethonStringSession)
3. [ssg.roj.im](https://ssg.roj.im)
4. [`npx tgsession`](https://github.com/Gowtham2003/tgsession)

## Database Credentials

If you run Xor from a place like where the storage is not permanent, we recommend using a database.

Xor currently supports MongoDB, PostgreSQL and Redis.

You can get a free cloud database from various providers. Here are some:

- [MongoDB Atlas](https://atlas.mongodb.com)
- [ElephantSQL](https://elephantsql.com)
- [Redis Cloud](https://redis.com/redis-enterprise-cloud/overview/)
- [Supabase](https://supabase.io)
