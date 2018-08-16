## build

After providing all required enviorment variables build fat jar file using `./gradlew stage` command from root project directory. Resulting jar can be found in `/reppery-backend/build/libs/` directory.

## execute

You can run fat jar built in prevoius step using `java -jar jarName.jar` command ran from `/reppery-backend/build/libs/`. Your local application instance should be accessible at `localhost:8080` URL.