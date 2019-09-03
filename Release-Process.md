## Release

Merge the _master_ branch to the _production_ branch

On the master branch, increment the version executing one of the following commands:

    ./gradlew :incrementMajorVersion -PVERSION_INCREMENT_BRANCH=master
    ./gradlew :incrementMinorVersion -PVERSION_INCREMENT_BRANCH=master