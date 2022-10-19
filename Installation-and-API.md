## Using your own credentials

You will need to register your app and get your own credentials from the
[Spotify for Developers Dashboard](https://developer.spotify.com/dashboard/).

To do so, go to your Spotify for Developers Dashboard, create your
application and register the following callback URI:

`http://localhost:PORTNUM/auth/callback`

*Replace PORTNUM w/ the port the server is using, example: http://localhost:1269/auth/callback.

Once you have created your app, create a file called `.env` in the `root` folder
of the repository with your Spotify credentials:

```bash
SPOTIFY_CLIENT_ID='my_client_id'
SPOTIFY_CLIENT_SECRET='my_client_secret'
SPOTIFY_REDIRECT_URI='my_callback_uri'
```

Another `.env` is required in the `client` folder with the following  info:

```bash
REACT_APP_AUTH_LOGIN=http://localhost:PORTNUM/auth/login
```
*Again, replace PORTNUM w/ the port the server is using, example: REACT_APP_AUTH_LOGIN=http://localhost:1269/auth/login.

## Spotify API
Full documentation of the [Spotify API](https://developer.spotify.com/console/player/)