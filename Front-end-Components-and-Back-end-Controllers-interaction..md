# Components

## Login Component.
<b>Uses service</b>: AuthService

<b>REST controller path</b>: /v1/api/auth/sing-in

<b>REST controller class</b>: AuthController

<b>HTTP Method</b>: POST

## Registration Component.
<b>Uses service</b>: AuthService

<b>REST controller path</b>: /v1/api/users

<b>REST controller class</b>: UserController

<b>HTTP Method</b>: POST

## Dashboard Component.
<b>Uses service</b>: ParkingLayoutService

<b>REST controller path</b>: /v1/api/layouts/{levelId}

<b>REST controller class</b>: ParkingLayoutController

<b>HTTP Method</b>: GET

<b>Parameters</b>: <b>levelId</b> - the UUID of level whose layout is wished to be displayed.

