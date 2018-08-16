## build trigger

Travis triggers new build whenewer it detects changes on reppery's github remote repository master branch.

## stages

CI/CD process managed by Travis CI has 4 following stages executed one by one:

- code coverage check by Jacoco Gradle plugin (coverage ratio has to be higher than 0.5)
- running unit and integration tests (all tests must pass)
- sonarcloud.io static code analysis (information only, does not affect deployment successfulness)
- heroku deployment (via gradle `stage` task)
