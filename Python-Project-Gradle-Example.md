Example of how to declare dependencies in Gradle for the build.

For more info see : https://github.com/linkedin/pygradle/blob/master/docs/getting-started.md#gradle
```
apply plugin: 'eclipse'
apply plugin: 'idea'
apply plugin: 'python'

dependencies {
    python 'pypi:requests:2.9.1'
    test 'pypi:mock:1.3.0'
}
```
