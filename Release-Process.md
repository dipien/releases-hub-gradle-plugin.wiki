## Initial Setup

Install the Github Changelog Generator

    gem install github_changelog_generator -v 1.13.2

## Release

Merge the _master_ branch to the _production_ branch

On the master branch, increment the version executing one of the following commands:

    ./gradlew :incrementMajorVersion -PVERSION_INCREMENT_BRANCH=master
    ./gradlew :incrementMinorVersion -PVERSION_INCREMENT_BRANCH=master

On the production branch execute the following commands:

    ./gradlew :closeGitHubMilestone --refresh-dependencies --stacktrace -PSNAPSHOT=false

Create a GitHub Release

On the production branch execute the following commands:

    ./gradlew :closeGitHubMilestone :generateChangelog --stacktrace -PSNAPSHOT=false
    ./gradlew publish -PLOCAL_UPLOAD=false --stacktrace -PSNAPSHOT=false

Release to Maven Central
* Go to https://oss.sonatype.org
* Log in
* "Build Promotion" -> "Staging Repositories"
* Verify the dependencies
* Check the repository, click on "Close" and then on "Release"

Merge the _production_ branch to the _master_ branch

Verify the dependencies on Maven Central
* Wait 10 minutes
  * https://repo.maven.apache.org/maven2/com/releaseshub
* Or wait a couple of hours
  * http://search.maven.org/#search%7Cga%7C1%7Cg%3A%22com.releaseshub%22