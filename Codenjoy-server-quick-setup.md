Currently to run Codenjoy project you need to follow these steps:
#### 1. Download and configure [PostgreSQL](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads)


     * You can find installation video [here](https://www.youtube.com/watch?v=RAFZleZYxsc)

#### 2. Create database and configure the connection through _application-postgres.yml_ file in CodingDojo\server\src\main\resources\

   database:
   *    host: localhost 
   *    port: 5432
   *    name: 'database name'
   *    user: 'username'
   *    password: 'password' 

#### 3. Run with these maven configuration parameters to build the game engine:

Working directory: C:/*your_directory_path*/codenjoy/CodingDojo/games/engine

with maven command: clean install -DskipTests=true -f pom.xml

#### 4. Run with these maven configuration parameters to build a game (I'm using kata cause is the closest to our idea):

Working directory: C:/*your_directory_path*/codenjoy/CodingDojo/games/kata

with maven command: clean install -DskipTests=true -f pom.xml

#### 5. Build the project with these maven configuration parameters:

Working directory: C:/*your_directory_path*/codenjoy/CodingDojo/server

with maven command: clean spring-boot:run -DMAVEN_OPTS=-Xmx1024m -Dmaven.test.skip=true -Dspring.profiles.active=postgres,kata,debug -Dcontext=/codenjoy-contest -Dserver.port=8080 -Pkata -f pom.xml
