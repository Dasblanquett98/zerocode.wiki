# Zero Code - Automated API testing has never been so easy

## Whats is zero code?

Zerocode makes it easy to create and maintain automated tests with absolute minimum overhead for [REST](https://github.com/authorjapps/zerocode/wiki/User-journey:-Create,-Update-and-GET-Employee-Details),[SOAP](https://github.com/authorjapps/zerocode/blob/master/README.md#soap-method-invocation-example-with-xml-input), [Kafka Real Time Data Streams](https://github.com/authorjapps/zerocode/wiki/Kafka-Testing-Introduction) and much more. It has the best of best ideas and practices from the community to keep it super simple, and the adoption is rapidly growing among the developer/tester community.

### Quick Links

For a quick introduction to Zerocode and its features, visit the 
+ [Zerocode Wiki](https://github.com/authorjapps/zerocode/wiki)
+ [User's guide](https://github.com/authorjapps/zerocode/wiki#developer-guide)
+ [Release frquency](https://github.com/authorjapps/zerocode/wiki/Zerocode-release-frequency-and-schedule)

### Introduction

Zerocode is a new lightweight, simple and extensible open-source framework for writing test intentions in simple JSON or YAML format that facilitates both declarative configuration and automation. 

Put simply, Zerocode alleviates pain and brings simplicity to modern API automation. The framework manages the response validations, target API invocations, load/stress testing and security testing in a unified way using simple YAML/JSON/Fluent steps, aka DSL.

## How alive is the project:

The project started in 7/Fev/2016 and has been updated since then. Eventhough from Out/2016 and Oct/2017 the number of merged PR were null.

![https://i.imgur.com/Ra2bMPv.png](https://i.imgur.com/Ra2bMPv.png)

## How important is it?

In today's world of automation, API testing sounds easy enough, but are we doing it in a way where these (tests) are easy to share, easy to maintain and easy to change? Probably not, because too much time gets wasted in preparing the test code in order to bring the final request fired against the target system, then too much code goes into assert, assertThat, assertNull, assertTrue, etc. and the cycle goes on, if the objects are hierarchal in nature, the complexity simply increases in serializing/deserializing/writing builders/pojo, etc. Then even if we take that approach, are we in a state where we could easily share the pojos/builders/serializers/desers, etc. and explain to the interfacing team what's going on inside them? Does the debugging become easy when the tests fail?

The consumer-contract tests should be readable and maintainable to both parties (service provider and service consumer), they should look simple enough and must contain the request, response in a readable structure to Business, as we share the JSON contracts with interfacing teams. Same goes with End to End integration tests too.

Zerocode goes extra miles and makes these aspects of testing life cycle so simple that you will do BDD and/or TDD without much effort, but with full clarity and focusing on business scenarios and ACs (Acceptance Criterias) with much more efficiency and accuracy.

## What is it good for?

Automated testing of REST APIs or SOAP APIs in a declarative fashion is still difficult in Java compared to the OSS frameworks provided by other programming languages like Python, JavaScript. These languages provide YAML or JSON or Fluent API interfaces or DSLs for easily writing test scenarios.


Zerocode brings similar simplicity to Java to validate a REST APIs/SOAP APIs in a declarative and configurable way.


Zerocode intends to solve many other testing challenges such as:

* Running tests in parallel
* Generating load/stress on the target server
* Writing tests using YAML, JSON or Java/Kotlin Fluent APIs
* Switching environments are configurable programmatically
* Running tests in a containerized way such as Docker
* Firing tests against multiple hosts in Microservices deployments

## What are the technologies involved?

Zerocode is developed in Java having JSON and YAML as possible interfaces to inputs.
