There are three types of test when developing a Spring application:
* Unit Tests - classic unit tests that do not rely on spring annotations or features. These are the fastest tests.
* Spring Context Tests - tests that require initialization of a few specific beans, minimal Spring features. These are slower than traditional unit tests, as they have the overhead of Spring initialization. Also referred to as lightweight integration tests.
* Spring Integration Tests - tests that require initialization of the full Application Context and include properties files etc. These are useful only as integration tests as they can be very slow.

## ContextConfiguration
`ContextConfiguration` - A class annotated with this can be considered a **lightweight integration test**. It is used to target loading specific configuration(s) for use in a test. It is a general Spring feature, and not specific to Spring Boot.

It does involve spring initialization so should be avoided where possible when writing tests, but it is less of an overhead that using @SpringBootTest.

## SpringBootTest
`SpringBootTest` - A class annotated with this is an **integration test**. It will load the entire spring Application Context, and consequently will likely include a significant startup cost.

Integration tests should be run judiciously during development. Although it is essential to run them during the build pipeline, particularly before deployment in any environment, they should not be run routinely during day-to-day development.

The SpringBootTest annotation provides the following features:
* Auto Configuration
* Application Properties Loading
* Component Scanning
* Embedded Web Server Support

## Spring Boot Starter Test Library
[Maven Library](https://mvnrepository.com/artifact/org.springframework.boot/spring-boot-starter-test) \ `spring-boot-starter-test`

When writing spring boot tests, you will almost always want to include the Spring Boot Test Starter library. It provides support for the following libraries out-of-the-box:
* Spring Test
* JUnit
* AssertJ
* Hamcrest
* Mockito
* JSON
* XML

This covers most of the standard testing libraries you will need.

## Build Configuration
When adding test dependencies to a build, it is important to remember to restrict the scope of the dependencies to ensure no test libraries end up getting packaged in the deployment artifacts and just generally to promote loose coupling.

### Maven Build Configuration
For Maven builds we use the <b>scope</b> tag to restrict libraries to tests.
<pre>
&lt;dependency>
  &lt;groupId>org.springframework.boot&lt;/groupId>
  &lt;artifactId>spring-boot-starter-test&lt;/artifactId>
  &lt;scope>test&lt;/scope>
&lt;/dependency>
</pre>

### Gradle Build Configuration
For Gradle builds, we use the **testImplementation** configuration.
<pre>
dependencies {
    testImplementation("org.springframework.boot:spring-boot-starter-test")
    testImplementation("org.mockito:mockito-core:5.12.0")
    testImplementation("org.junit.jupiter:junit-jupiter-api:5.10.0")
}
</pre>