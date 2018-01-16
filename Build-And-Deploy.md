![Tymly Logo](https://github.com/wmfs/tymly/blob/master/packages/tymly-doc-generator/hugo-site/content/images/tymly-logo.png)

_An open source low-code platform - that's built for collaboration_

[![Build Status](https://travis-ci.org/wmfs/tymly.svg?branch=master)](https://travis-ci.org/wmfs/tymly) [![JavaScript Style Guide](https://img.shields.io/badge/code_style-standard-brightgreen.svg)](https://standardjs.com) [![lerna](https://img.shields.io/badge/maintained%20with-lerna-cc00ff.svg)](https://lernajs.io/) [![license](https://img.shields.io/github/license/mashape/apistatus.svg)](https://github.com/wmfs/tymly/blob/master/LICENSE) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/wmfs/tymly/blob/master/CONTRIBUTING.md) [![Gitter](https://badges.gitter.im/wmfs/tymly.svg)](https://gitter.im/wmfs/tymly?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=body_badge) [![Greenkeeper badge](https://badges.greenkeeper.io/wmfs/tymly.svg)](https://greenkeeper.io/)

Tymly is a monorepo using [Lerna](https://lernajs.io/) to install and manage
the various package dependencies.  While it's perfectly possible to happily develop using 
only ```npm``` and ```lerna```, the scope of these tools is limited to node package management 
(the clue is in the name!).  Consequently, to ease our build and deployment automation, we layer
another tool, in our case [Gradle](https://gradle.org/), over the top of them.

## Pre-requisites
* Node
* JVM
* Docker Tools

### Very Brief Gradle Intro
Gradle is an extensible build tool, written in Groovy and running on the Java Virtual Machine.  It is portable across platforms.  If you're on Windows wherever you see ```./gradlew``` in the notes below simply substitute ```gradlew```. Gradle bootstraps itself so there is nothing to manually install, beyond the JVM itself which you probably already have.

## Build and Test

```bash
$ ./gradlew test
```

Running the __test__ target runs the tests for every package, plugin, and blueprint in the
Tymly monorepo.  On the face of it, this may not sound hugely different from ```lerna run test```,
but the gradle build is doing a little more work for us.

The test target performs the following steps
* npm install
* lerna bootstrap
* start a local PostGres server
* run all the tests
* shutdown PostGres

Gradle can automatically download, unpack, and cache PostGres so that it can start it 
afresh for each test run.  At the end of the test run, the database is discarded.  If you 
don't want to use the embedded PostGres server, set the PG_CONNECTION_STRING environment 
variable to point to your PostGres server of choice and the Gradle build will use that instead.

Each testable package is run separately, in its own Node process.

Each testable package, plugin, or blueprint has a test task created for it, so it's possible to
run a subset of the tests should you so wish.  For example, 
```bash
$ ./gradlew testStatebox testHl-pg-client 
```
would only run the Statebox and Hl-pg-client tests, but would still perform ```lerna bootstrap``` and
start Postgres for the test run.  To see a list of all available test targets, run 
```bash
$ ./gradlew tasks
```

For ease of integration with Jenkins and similar CI tools, use the __ci_test__ target which captures 
the test results to xUnit compatible XML files in the ```build/test``` directory.

## Bundling and Deployment
```
$ ./gradlew bundle
``` 

The __bundle__ target packages a deployable Tymly tarball. It includes all the necessary npm packages, while excluding dev-dependencies and test code.  To deploy, it simply needs to be untarred.  The is no need to run ```npm install```, ```lerna bootstrap``` or anything else that will pull random code from the Internet.  That's already done, so you're good to go. 

```
$ ./gradlew dockerBuild
``` 
The __dockerBuild__ task takes the tarball created by __bundle__ and uses it to build a runnable Docker image.  In fact it builds two images
* __tymly-core__ containing the Tymly server with a default configuration
* __tymly__ which builds on Tymly server to with WMFS specific authentication configuration

The __dockerPush__ target retags the __tymly-core__ and __tymly__ Docker images with the __wmfs__ organisation tag and pushes them to the Docker Hub.  