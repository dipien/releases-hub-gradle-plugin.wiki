## Initial Setup

Install the Github Changelog Generator

    gem install github_changelog_generator -v 1.15.0

## Release

Merge the _master_ branch to the _production_ branch

Create a GitHub Release

On the _production_ branch execute the following command:

    ./gradlew :closeGitHubMilestone :generateChangelog publish publishPlugins closeAndReleaseRepository -PLOCAL_UPLOAD=false -PSNAPSHOT=false --refresh-dependencies --stacktrace --no-parallel -Dorg.gradle.internal.publish.checksums.insecure=true

Release to Maven Central
* Go to https://oss.sonatype.org
* Log in
* "Build Promotion" -> "Staging Repositories"
* Verify the dependencies
* Check the repository, click on "Close" and then on "Release"

Merge the _production_ branch to the _master_ branch

On the master branch, increment the version executing one of the following commands:

    ./gradlew :incrementMajorVersion -PVERSION_INCREMENT_BRANCH=master
    ./gradlew :incrementMinorVersion -PVERSION_INCREMENT_BRANCH=master

Verify the dependencies on Maven Central
* Wait 10 minutes
  * https://repo.maven.apache.org/maven2/com/releaseshub/
* Or wait a couple of hours
  * http://search.maven.org/#search%7Cga%7C1%7Cg%3A%22com.releaseshub%22