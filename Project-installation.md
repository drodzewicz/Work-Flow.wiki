## Requirements

\*_lower versions not tested_

- Mongo _(7.x.x)_
- Node _(18.16.x)_
- Yarn _(1.22.x)_
- Typescript _(5.x.x)_

## Environment variables

_\*you can find `.env.exmaple` files in both **service** and **client** sub directories._

_\*simply copy the example file and rename it to `.env`_

### Server

- **PORT** _(required)_- port which the server will run on
- **DB_URI** _(required)_ - URI for the database which you will use/ For local development it will probably be hosted on `mongodb://localhost:27017/<name-of-the-database>`
- **ACCESS_TOKE_SECRET** - a string which will be used to encode the JWT access token
- **REFRESH_TOKE_SECRET** - a string which will be used to encode the JWT refresh token
- **DB_SEED** _(true, false)_= an optional setting which will allow for the usage of `/seed` endpoint for generating random data in the database.
- **CORS_URL** _(required in development)_ - used for development purposes to whitelist clients (client URL)
- **APP_ROUTE_PREFIX** - API route prefix, specify how API endpoints are accessed in yuor application, eg. `localhost:8080/<prefix>/task` default value is `api`

### Client

- **VITE_API_URL** _(required in development)_ - specify the URL to the API which will be served to the client
- **VITE_DEMO_USER_USERNAME** - username of the user which will be preseted to visitors to demo the pass
- **VITE_DEMO_USER_PASSWORD** - password of the user which will be preseted to visitors to demo the pass

## Instalation steps

_\* This project is setup with `yarn workspaces` which means that you can call all your commands from the root directory and don't have to `cd` into server or client directories to install or run any specific scripts_

1. Setup Database. If you are using docker you can use the `docker-compose.yml` file to setup mongodb, just run `docker-compose up -d`.
2. In root directory run `yarn install` - all of the dependancies for client and server will be installed.