|          Endpoints         |   Method   |   Request Body   |  Request Param  |   Response Status   |  Response Body  |
|----------------------------|------------|------------------|-----------------|---------------------|-----------------|
|   "<b>/v1/api/users</b>"   |    GET     |       NONE       |       NONE      |         200         | List\<UserDTO\> |
|   "<b>/v1/api/users</b>"   |    POST    |     UserDTO      |       NONE      |         201         |       NONE      |
|   "<b>/v1/api/users</b>"   |    PUT     |     UserDTO      |   ?username=    |         204         |       NONE      |
|   "<b>/v1/api/users</b>"   |    PUT     |       NONE       |   ?username=    |         201         |       NONE      |
|   "<b>/v1/api/users</b>"   |   DELETE   |       NONE       |   ?username=    |         201         |       NONE      |
| "<b>/v1/api/auth/sing-in</b>" |  POST  |  LoginDTO  |  NONE  |  200  | AuthenticationResponse(token)  |
|  "<b>/v1/api/booking</b>"  |  POST  |  ParkingDTO  |  NONE  |  200  |  ParkingLotDTO  |