# Running the Server
## Pick a Profile

There are currently two different [profiles](https://www.baeldung.com/spring-profiles) that AbeChatServer can be run with. In order to switch between them, you must set the SPRING_PROFILES_ACTIVE environment variable to either dev or release.

### dev

The dev profile is meant to be used for for fast feedback, easy setup, and full control of the AbeChatServer data. It tells AbeChatServer to use an in-memory database instead of a Postgres database, creates the AbeChatServer tables, then runs whatever SQL scripts are in resources/dev/db/migration to populate those tables. Each time you run in dev mode, you get a clean slate data-wise and get to choose what the data looks like on startup, without having to manage a separate Postgres database.

Note: This approach offers a lot of flexibility, but may prove to be limiting due to the use of two separate databases. These profiles may change in the future, but for now this should be useful.
### release

The release profile is the profile used "in production". This profile tells AbeChatServer to look for a Postgres database to connect to. It is highly recommended that you run AbeChatServer with this profile before completing a feature to see how it behaves in a "production" environment, at least until we get some automated testing setup.

On top of setting SPRING_PROFILES_ACTIVE, you also need to set the following environment variables.
```
ABECHAT_PSQL_URL
ABECHAT_PSQL_USER
ABECHAT_PSQL_PASSWORD
```

ABECHAT_PSQL_URL should have the form `jdbc:postgresql://[host]:[port]/abechat`, and should point to whatever Postgres database you want to connect to. ABECHAT_PSQL_USER and ABECHAT_PSQL_PASSWORD are the credentials to the database.

If you get a EnvironmentInitException thrown in the logs, you are missing one of these environment variables.

## Running Via the Command Line the Old Fashioned Way

Note: If running with the release profile, you need to have a Postgres database setup somewhere and the appropriate environment variables set as described above

Run this to build the server from the AbeChatServer root directory (Linux).

```shell
./gradlew bootJar
```

Make sure you have set the SPRING_PROFILES_ACTIVE environment variable to your desired profile (dev or release). Here's an example for Linux.

```shell
export SPRING_PROFILES_ACTIVE=dev
```

Then run this to start the server (again from the AbeChatServer root directory)

```shell
java -jar build/libs/AbeChatServer-0.0.1-SNAPSHOT.jar
```

The version of that jar will change in the future.

Note: This approach requires Java 21 be set as your default Java runtime, or specified via the JAVA_HOME environment variable (I think, I haven't tested this out yet)

## Using Docker Compose

The docker-compose.yml file in the root directory currently has three different services that can be used to run AbeChatServer.

All of the following services can be run from the command line like this.
```shell
docker compose up <service>
```

### Service `abechat-server-d`
This service will run AbeChatServer with the `dev` profile. This has no external dependencies, so does not require any environment variables to be set or databases to be running.

Linux Command Line: `docker compose up abechat-server-d`

### Service `abechat-server-r`
This service will run AbeChatServer with the `release` profile. This relies on a Postgres database, and when started will also automatically start up a Postgres database first. To run this docker service, you need a `.env` file created in the same directory as `docker-compose.yml` with the following environment variables set in them.

```
ABECHAT_PSQL_URL=jdbc:postgresql://db:5432/abechat
ABECHAT_PSQL_USER=
ABECHAT_PSQL_PASSWORD=
ABECHAT_DB=abechat
```

The user and password can be whatever you want. Keep in mind that once you've started the Postgres database via docker (The `db` docker service in `docker-compose.yml`), those credentials can't change (unless you do some docker stuff to destroy the volume `db` uses). Make sure they are set before running for the first time. The `.env` file is not meant to be committed to source control.

### Service `abechat-server-r-rs`
This starts up a Redis service on top of what `abechat-server-r` does. When running locally, you shouldn't ever need to run AbeChatServer in this way. This is mostly meant for actual production.


## Docker Desktop With VSCode(Windows)

Download the docker desktop client from their website
Download the 'docker' and 'dev container' extensions in vscode
IMPORTANT Make sure your .env file is populated before proceeding
While docker desktop is running, right click docker-compose.yml and select 'compose up'
A terminal should load and run through the docker setup for this project
Once the setup is complete check the docker desktop and you should see the abechat containers populated and running!

## Intellij IDEA

You'll need to setup a Run Configuration. Here is an example. image

This configuration should be in source control, and Intellij IDEA may pick it up automatically for you.

Remember, you have to set a profile. My version of Intellij IDEA gives me a text field for it. If you do not have that option, you should be able to set it up via environment variables from the run configuration popup.

Again, if you are running with the release profile, you'll need a database setup and the appropriate environment variables set.