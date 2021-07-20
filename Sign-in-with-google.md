This page briefly mentions a couple of important details about the "sign in with google" feature.

## Developing
The "sign in with google" button will not work when developing locally if the page is accessed through for example "0.0.0.0:8000". Always use "localhost:8000" as recommended by [google](https://developers.google.com/identity/gsi/web/guides/get-google-api-clientid):

>Key Point: Add both http://localhost and http://localhost:<port_number> to the Authorized JavaScript origins box for local tests or >development.

Another requirement is that a .env file with the following line should be present in the root of [WebMark2](https://github.com/quantum-ohtu/WebMark2)

> GOOGLE_CLIENT_ID = '{insert client id here}'

## Changing/getting a new client id.
If there is a need to get a new client id or there isn't one available, a new one can be created according to [this](https://developers.google.com/identity/gsi/web/guides/overview) documentation by google.

