## Circle CI configuration

Create an `upgradeDependencies` job:

```
  upgradeDependencies:
    steps:
      - checkout
      - run:
          name: Upgrade Dependencies
          command: ./gradlew upgradeDependencies -PpullRequestEnabled=true --stacktrace
```

Create an `upgradeDependencies` weekly workflow for you development branch (`master` in this case):

```
  upgradeDependencies:
    triggers:
      - schedule:
          cron: "0 0 * * 0"
          filters:
            branches:
              only:
                - master
    jobs:
      - upgradeDependencies
```

## Environment Variables

Create the following Circle CI environment variables: `gitHubUserEmail`, `gitHubUserName` & `gitHubWriteToken`