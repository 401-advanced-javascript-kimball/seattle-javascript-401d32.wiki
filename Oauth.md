# Oauth

## Auth as a service

### Oauth Standard:
- You have to create and "aap" on the Oauth providers system.
- Reirect URI - URI to ypur pwn service.
- Client ID - A handsher credential that uiudentifies ypur application as one tha is authorized to use the authe providers Oauth.
- Client Secret = server side credential that makes sure your application is who you ssay you are.
- Scopes - what in fornmation, does your app need from the auth service.

### Four Roles

- **Client:** the front end that attempts to make use of user info.
- **Authorization Server:** The Oauth services server.
  - urls:
    - url for sending a request for GRANT CODE.
    - url for sending requests for Auth Token.
    - possible other for making a request for user info.
- **Resources Server:** The application server that has protected resources.
- **The User:** The owner of both the auth servers account info, and the owner of the resources servers info.
  - the person who wants access to something.

  