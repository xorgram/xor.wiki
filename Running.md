Currently, there are 2 methods to get your Xor running:

1. [Heroku](#heroku)
2. [On your server](#on-your-server)

Please [get your credentials](./Configuring) before reading the below
instructions.

## Methods

### Heroku

[![Deploy to Heroku](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy/?template=https://github.com/xorgram/heroku)

1. Click the button above.
2. Login if you haven’t already.
3. Put in your credentials.
4. Click the “Deploy” button.

### On Your Server

1. Make sure that you have Node.js installed.
2. Create a `.env` file.
3. Put your credentials inside it.

#### Linux

4. Run the following:

```bash
wget -qO- https://raw.githubusercontent.com/xorgram/xor/main/scripts/start.sh | sh
```

#### Windows

4. Run the following:

```powershell
iwr https://raw.githubusercontent.com/xorgram/xor/main/scripts/start.ps1 -useb | iex
```

## What’s next?

See [Get started](./Get-started).
