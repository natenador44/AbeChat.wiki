# Creating a User
## Linux
```
curl -X POST http://localhost:8080/abechat/api/user/create -d '{"username": "<user>", "password": "<password>"}' -H "Content-type: application/json" -H "X-API-KEY: hello"
```
The X-API-KEY does not matter at the moment. Eventually this will either be gone or you'll need an actual api key.