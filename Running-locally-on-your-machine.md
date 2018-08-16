## build

After providing all <a href="https://github.com/szotaa/reppery/wiki/Required-environment-variables">required enviorment variables<a/> for prod profile build fat jar file using `./gradlew stage` command from root project directory. Resulting jar can be found in `/reppery-backend/build/libs/` directory.

## execute

You can run fat jar built in prevoius step using `java -jar jarName.jar` command ran from `/reppery-backend/build/libs/`. Your local application instance should be accessible at `localhost:8080` URL.