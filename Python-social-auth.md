<!-- markdownlint-disable MD041 -->
WebMark doesn't store any passwords for security reasons. Authentication is done by other services using OAuth2 and implemented with [Python Social Auth](https://python-social-auth.readthedocs.io/en/latest/index.html). The required configuration is at the end of `settings.py`.
<!-- markdownlint-enable MD041 -->

To make it work, you need to register WebMark in all authentication providers to be supported. Currently ORCiD, Google and Facebook are supported. The keys and secrets are in the `.env` file on the staging server. However, do not use those for development!! Set up a new registration at least with Google for local development and testing. Put this key and secret in your local `.env` file. For development you only need one registered authentication provider. You can share this file with fellow developers, but do NOT post it on GitHub (you'd make a fool of yourself).

### If you goof

In case you inadvertly publish the credentials, you can reset the secret key in all of the services. Just remember to copy the new secrets to your `.env` and restart your server.

- Google: Click the OAut 2.0 Client ID name on the _Credentials_ page and click RESET SECRET at the top of the page
- ORCiD: Click on the pencil icon to the right of your app name and click on Reset client secret
- Facebook: In your app's Settings > Basic click on App Secret _Show_ and then _Reset_

If you pushed your `.env` to GitHub then you can clear the history with:

```SHELL
git rm --cached .env
git commit --amend -CHEAD
git push
```

`.env` is in `.gitignore` but in some circumstances Git may insist on tracking it. In that case use:

```SHELL
    git update-index --assume-unchanged .env
```

## Google

Setting up Google OAuth requires several steps. However, it is good for development use since you can point it to `localhost` using http (sans TLS). This will guide you through the required fields:

1. Log in [Google Developer Dashboard](https://console.developers.google.com/). You may need to promote your Google ID to a developer ID.
2. Set up the _OAuth consent screen_ first:
    1. User-Type: External (you can later publish your app to any user)
    2. App name: QuantMark (or WebMark or whatever)
    3. User support email: youremail@gmail.com
    4. Application home page: <https://ohtup-staging.cs.helsinki.fi/qleader/>
    5. Authorized domains: helsinki.fi
    6. Developer contact information: youremail@helsinki.fi (or whatever)
    7. (Next page)
    8. Add scopes:
        - ../auth/userinfo.email
        - ../auth/userinfo.profile
        - openid
    9. (Next page)
    10. Add your own and you fellow developers' Google IDs
3. Set up _Credentials_ next:
    1. Click on Create credentials > OAuth Client ID
    2. Application type: Web application
    3. Name: QuantMark (or whatever)
    4. Authorized redirect URIs:
        - <http://localhost:8000/complete/google-oauth2/>
        - <http://127.0.0.1:8000/complete/google-oauth2/>
        - (For staging only: <https://ohtup-staging.cs.helsinki.fi/qleader/complete/google-oauth2/>)
    5. Click Create and copy the Client ID and secret to your `.env`

## ORCiD

ORCiD IDs are popular with researchers, but ORCiD will only redirect to https URLs. Setting up certificates for your developments server is a pain. Otherwise ORCiD is fairly straightforward to set up:

1. Log in to [ORCiD developer](https://orcid.org/developer-tools)
2. Create a new app:
    1. Name of your application: QuantMark (or WebMark or whatever)
    2. Your website URL: <https://ohtup-staging.cs.helsinki.fi/qleader/>
    3. Description or your application: Quantum chemistry experiment register (or whatever)
    4. Redirect URIs: <https://ohtup-staging.cs.helsinki.fi/qleader/complete/orcid/>
    5. The Save button is a graphic on the right about halfway down vertically
3. You may need to click on Show details to see the Client ID and Secret. Copy them to your `.env`

## Facebook

You can use Facebook for development as well, if you change "Enforce HTTPS" to No.

1. Log in to [Facebook for Developers](http://developers.facebook.com/) You may need to promote your account to a developer ID.
2. Switch to My Apps and click on Create App
    1. Choose Consumer
    2. App Display Name: QuantMark (or WebMark or whatever)
    3. App Contact Email: youremail@helsinki.fi (or whatever)
3. Add Facebook Login to your app by clickin Set up, but don't run the Quickstart
4. On the left, select Facebook Login > Settings
    1. Valid OAuth Redirect URIs: <https://ohtup-staging.cs.helsinki.fi/qleader/complete/facebook/>
    2. "Client OAuth Login", "Web OAuth Login", "Enforce HTTPS" and "Use Strict Mode for Redirect URIs" should be Yes by default
    3. "Force Web OAuth Reauthentication", "Embedded Browser OAuth Login", "Login from Devices" and "Login with the JavaScript SDK" should be No by default
    4. Remember to save!
5. On the left, select Settings > Basic to see App ID and App Secret and copy them to your `.env`

## 🔴 Disclaimer

The user interfaces for the ID providers change frequently. This was valid as of the summer of 2021.
