# Info

The originOS server allows you to log into your accounts and sync things like your profile picture, username, accent colour and a few other things over any originOS installation, on any computer.

This was mostly implemented for fun but you can store extra data along with your account if you want.

# Commands

## New_Account

Terminal: `network "signup" [username] [plaintext_password]`

### Possible errors:

- "Account Missing Password" (you didn't send a password)
- "Account Missing Username" (you didn't send a username)
- "Account Missing User ID" (you didn't send a user id)
- "Account Cannot Be Bigger Than 1kb" (Your username is wayyyyyyyyyy to long)

## Update

Terminal: `network "update" [key] [value]`

Some keys are:

- pfp (url to an image that is used as your profile picture)
- email (It's your email)
- accent (This is the accent colour that is linked to your account)

## Link

Terminal: `network "link" [platform] [value]`

Supported platforms:

- Discord (Value is your discord id)
- Github (Value is your github username)

## Login

This command allows you to log into an origin account

terminal: `network "login" [username] [password_as_plaintext]`

Your payload is sent in this format

```
[
  "Username",
  "Hashed MD5 Password"
]
```

### Responses:

- "Invalid Details" The login details are wrong
- "Successful Login" You are now logged in on the server

## Get_Account_Username

Terminal: `network "search" [username]`

### Example response:

(Asked for "Mistium")
```
[
  {
    "userid": "acc\origin:d7821d6c604a182d634c",
    "username": "Mistium",
    "pfp": "https://cdn.discordapp.com/avatars/603952506330021898/6ae8c3eb990a3989be5cc92892336d33",
    "accent": "#57cdac"
  }
]
```

### Errors:

- "Account Not Found" - if the account doesn't exist you will get this message

## Get_Account_IP

Returns a list of all accounts that have been logged in or created with your ip in the past

Terminal: `account fetch_mine`

Example:

```
[
  {
    "userid": "acc\origin:d7821d6c604a182d634c",
    "username": "Mistium",
    "pfp": "https://cdn.discordapp.com/avatars/603952506330021898/6ae8c3eb990a3989be5cc92892336d33",
    "accent": "#57cdac"
  },
  {
    "userid": "acc\origin:7a5d9497b50ba953a888",
    "username": "Mist2",
    "pfp": "https://cdn.discordapp.com/avatars/603952506330021898/6ae8c3eb990a3989be5cc92892336d33",
    "accent": "#57cdac"
  }
]
```

Or if you have no previous accounts you will be returned `[]`

## Ping

This command requires only your current timestamp, it returns an integer of how many milliseconds it took to receive the ping back.

Terminal: `ping`

## Myself

This command returns the data for the account you are currently logged into.

Terminal: `account details`

If you aren't logged in: `Not Logged In`