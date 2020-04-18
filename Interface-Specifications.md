|     Endpoints     |   Method   |   Request Body   |  Request Param  |   Response Status   |  Response Body  |
|-------------------|------------|------------------|-----------------|---------------------|-----------------|
|   <b>/v1/api/users</b>   |    GET     |       NONE       |       NONE      |         200         | List\<UserDTO\> |
|   /v1/api/users   |    POST    |     UserDTO      |       NONE      |         201         |       NONE      |
|   /v1/api/users   |    PUT     |     UserDTO      |   ?username=    |         204         |       NONE      |
|   /v1/api/users   |    PUT     |       NONE       |   ?username=    |         201         |       NONE      |
|   /v1/api/users   |   DELETE   |       NONE       |   ?username=    |         201         |       NONE      |
| /v1/api/auth/sing-in |  POST  |  LoginDTO  |  NONE  |  200  | AuthenticationResponse(token)