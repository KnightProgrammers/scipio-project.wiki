Explanation of evert CI job and the process behind it

# Production Release

## Trigger

* Manual
  * Parameters: 
    * Tag

## Description

Deploy the selected version into `Production` environment

## Validations

> No validations

## Actions

* Deploy Web Client into `Production` environment
* Deploy Graphql Server into `Production` environment
* Deploy Cron Jobs into `Production` environment

# On Merge to Main - Staging Release

## Trigger

* Commit to `main` branch

## Description

Deploy the latest commit into `Staging` environment 

> [!NOTE]
> The linter and the tests are run in case an admin merge a pull request without passing the checks

## Validations
* Lint:
  * Web Client project
  * Graphql Server project
  * Cron Jobs project
  * DB Seed project
  * Data Cleaner project
  * Infra package
  * E2E tests 
* Ingration Tests
  * Cron Jobs
* E2E - Regression suite

## Actions

* Deploy Web Client into `Staging` environment
* Deploy Graphql Server into `Staging` environment
* Deploy Cron Jobs into `Staging` environment

# On Pull Request - Testing Release

## Trigger

* On Pull Request - creation/update
  * Target: `main` branch

## Description

Creates a temporal `Test` environment to deploy the changes and validates the sugested changes

## Validations
* Lint:
  * Web Client project
  * Graphql Server project
  * Cron Jobs project
  * DB Seed project
  * Data Cleaner project
  * Infra package
  * E2E tests 
* Ingration Tests
  * Cron Jobs
* E2E - Regression suite

## Actions

* Create a unique `Test` environment per pull request if not exist 
* Deploy Web Client into `Test` environment
* Deploy Graphql Server into `Test` environment
* Deploy Cron Jobs into `Test` environment

# Clean Up Testing Environment

## Trigger

* On Pull Request - close
  * Target: `main` branch

## Description

> Remove temporal `Test` environment for the merged pull request

## Validations

> No validations

## Actions

* Delete temporal `Test` environment associated with the pull request 

# DB Seed Population

## Trigger

* Manual
  * Parameters: 
    * Environment
      * Default: `Staging`

## Description

Populate the DB with the required system data in the selected environment

## Validations

> No validations

## Actions

* Populate the DB with the required system data 

# Demo User Generation/Update

## Trigger

* Manual
  * Parameters: 
    * Environment
      * Default: `Staging`
* Cron
  * Schedule: Every night at 00:00 Montevideo timezone (UTC-03:00)
  * Parameters: 
    * Environment
      * Default: `Staging`

## Description

Recreates demo user data

## Validations

> No validations

## Actions

* Remove Demo user data
* Generate Demo user data

# Deploy Smoke Check

## Trigger

* On Deployment Success

## Description

Execute a smoke test over the successfully deployed environment

## Validations

* E2E - Smoke suite on the deployed environment