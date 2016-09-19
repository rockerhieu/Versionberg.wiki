A minimal configuration should look like:
```groovy
versionberg {
    major 1
    minor 0
    patch 0
}
```

You can use your own version code, version name format with `VersionBerg`. Available variables are:
* major
* minor
* patch
* build
* commitCount
* commitSha

## Example
```groovy
versionberg {
    major 1
    minor 0
    patch 10
    nameTemplate '${major}.${minor}-SNAPSHOT'
    codeTemplate '(((${major} * 100) + ${minor}) * 100) * 100000 + ${build}'
}
```