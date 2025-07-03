# User Storage
When a user is created, either via the web UI or by some other means, the password for that user is hashed using [Argon2](https://en.wikipedia.org/wiki/Argon2). Hashing is "one way encryption" that results in a unique set of characters for any input. It's not meant to be "un-hashed" back into the original password. In fact, it is very, very difficult to figure out what the original password was that created the hash. The only way is to guess passwords and compare their hashes to the stored hash.
That's effectively how the Abechat login works. When a password is entered, it is hashed and compared to the hash stored with the user trying to log in. A hash that matches results in a successful login, otherwise a failure.

# Web UI Security
The Web UI uses Spring Session to handle security. Once a user successfully logs in, they receive a session id from Spring that can be used to access restricted pages. Each request to restricted Web UI pages requires that session id be sent along as a header. Luckily, browsers should do this automatically.

# API Security
Along with the Web UI, there is an API that mimics the functionality offered by the Web UI. This is in place so other clients can be created.
All endpoints that start with `/api` require an API Key be sent along in the header of each request. The end goal would be that someone with the proper access could generate an API Key and give it to a developer that wants to create their own client. That API Key would be stored server side, and any request that comes in via the API will verify that the key is valid. If it is, that operation can proceed. Otherwise it is denied.