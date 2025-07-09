Running the Server
Pick a Profile

There are currently two different [profiles](https://www.baeldung.com/spring-profiles) that AbeChatServer can be run with. In order to switch between them, you must set the SPRING_PROFILES_ACTIVE environment variable to either dev or release.
dev

The dev profile is meant to be used for for fast feedback, easy setup, and full control of the AbeChatServer data. It tells AbeChatServer to use an in-memory database instead of a Postgres database, creates the AbeChatServer tables, then runs whatever SQL scripts are in resources/dev/db/migration to populate those tables. Each time you run in dev mode, you get a clean slate data-wise and get to choose what the data looks like on startup, without having to manage a separate Postgres database.

Note: This approach offers a lot of flexibility, but may prove to be limiting due to the use of two separate databases. These profiles may change in the future, but for now this should be useful.
release

The release profile is the profile used "in production". This profile tells AbeChatServer to look for a Postgres database to connect to. It is highly recommended that you run AbeChatServer with this profile before completing a feature to see how it behaves in a "production" environment, at least until we get some automated testing setup.

On top of setting SPRING_PROFILES_ACTIVE, you also need to set the following environment variables.

ABECHAT_PSQL_URL
ABECHAT_PSQL_USER
ABECHAT_PSQL_PASSWORD

ABECHAT_PSQL_URL should have the form jdbc:postgresql://[host]:[port]/abechat, and should point to whatever Postgres database you want to connect to. ABECHAT_PSQL_USER and ABECHAT_PSQL_PASSWORD are the credentials to the database.

If you get a EnvironmentInitException thrown in the logs, you are missing one of these environment variables.
Running Via the Command Line the Old Fashioned Way

Note: If running with the release profile, you need to have a Postgres database setup somewhere and the appropriate environment variables set as described above

Run this to build the server from the AbeChatServer root directory.

./gradlew bootJar

Make sure you have set the SPRING_PROFILES_ACTIVE environment variable to your desired profile (dev or release). Here's an example for Linux.

export SPRING_PROFILES_ACTIVE=dev

Then run this to start the server (again from the AbeChatServer root directory)

java -jar build/libs/AbeChatServer-0.0.1-SNAPSHOT.jar

The version of that jar will change in the future.

Note: This approach requires Java 21 be set as your default Java runtime, or specified via the JAVA_HOME environment variable (I think, I haven't tested this out yet)
Using Docker

The docker-compose.yml file in the root directory is setup for release mode. Using this makes running in release mode a lot easier. This approach relies on there being a .env file with the following environment variables set in it in the same directory as docker-compose.yml.

ABECHAT_PSQL_URL=jdbc:postgresql://db:5432/abechat
ABECHAT_PSQL_USER=
ABECHAT_PSQL_PASSWORD=
ABECHAT_DB=abechat

So basically the ls command should give an output like this

>> la -a
.  ..  AbeChatServer  docker-compose.yml  .env  .git  .github  .gitignore  Readme.md

The user and password variables can be whatever you want them to be, as far as I know. These values are not and should not be committed to source control.
CLI

If you wish to start both a Postgres database and AbeChatServer, all you need to run is this (removing the -d if you want to follow the logs).

docker compose up -d

This will first start up a postgres database (that you can connect to with DBeaver or Datagrip or whatever you use using the url and credentials you setup in the .env file). It will then start up AbeChatServer in release mode and pass in the appropriate environment variables to connect to the database that was just spun up.

If you only want to start up the database and run AbeChatServer a different way or at a different time, you can run this (removing the -d if you want to follow the postgres logs).

docker compose up db -d

You're now free to run AbeChatServer however you wish. If you want to run with docker compose, you can run this command.

docker compose up abechat-server

You can also run the old fashioned way described above or through your IDE.
Docker Desktop With VSCode(Windows)

Download the docker desktop client from their website
Download the 'docker' and 'dev container' extensions in vscode
IMPORTANT Make sure your .env file is populated before proceeding
While docker desktop is running, right click docker-compose.yml and select 'compose up'
A terminal should load and run through the docker setup for this project
Once the setup is complete check the docker desktop and you should see the abechat containers populated and running!
Intellij IDEA

You'll need to setup a Run Configuration. Here is an example. image

This configuration should be in source control, and Intellij IDEA may pick it up automatically for you.

Remember, you have to set a profile. My version of Intellij IDEA gives me a text field for it. If you do not have that option, you should be able to set it up via environment variables from the run configuration popup.

Again, if you are running with the release profile, you'll need a database setup and the appropriate environment variables set.