Explanation of evert CI job and the process behind it

# Production Release

## Trigger

* Manual
  * Parameters: 
    * tag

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

## Validations

* Web Client: Lint and Build
* Web Client: Lint and Build
* Web Client: Lint and Build
* Web Client: Lint and Build
* Ingration Tests
  * Cron Jobs
* E2E - Regression suite

## Actions

* Deploy Web Client into `Production` environment
* Deploy Graphql Server into `Production` environment
* Deploy Cron Jobs into `Production` environment

# On Pull Request - Testing Release

## Trigger

## Description

## Validations

## Actions

# Clean Up Testing Environment

## Trigger

## Description

## Validations

## Actions

# DB Seed Population

## Trigger

## Description

## Validations

## Actions

# Demo User Generation/Update

## Trigger

## Description

## Validations

## Actions

# Deploy Smoke Check

## Trigger

## Description

## Validations

## Actions