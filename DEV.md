A Bootstrap project for creating application/configuration/customizations for PaperTrail

See gradle-build and build-tools

## Quick Start

```

python3 -m pip install --user cookiecutter

#clone your git repo eg. (git clone git@github.com:Me/MyProject.git)
cd MyProject
python3 -m cookiecutter --no-input -f git@github.com:egis/ProjectBootstrap.git name=MyProject directory_name=.

yarn
gradle setup
gradle idea

<add  your project files>
git commit -m "initial commit" -A
git push origin master
```

### Updating
You can update an existing project using:
```
cd MyProject
python3 -m cookiecutter --no-input -f git@github.com:egis/ProjectBootstrap.git name=MyProject directory_name=.
```

## Dependencies

* Gradle
* Java 8 SDK
* Python 3
* PaperTrail CLI
* Node.js

## Directory Structure

* `upgrade` A PT-SCRIPTS folder - Only included in the `-upgrade` bundle
* `install` A PT-SCRIPTS folder - Only included in the `-install` bundle
* `resources` Import / updates documents using a node structure - See System Nodes
e.g.
```
System/
	scripts/
	reports/
	images/
	templates/
```
* `src` Javascript or Groovy based source files
* `test` Groovy based source files see Java Remote API
* `libs` JAR dependencies required by Groovy `src` classes
* `test-libs` JAR dependencies required Groovy `test` classes
* `package.json`
* `build.gradle`


## Building

### Using the pt cli:
* `pt build` OR `pt build --watch`

### Using the underlying tools directly

* `gradle setup`  
downloads Java dependencies to `libs` and `test-libs`
* `gradle upgrade` or `gradle install`  
create and installation package to `build/distributions`  
* `npm run build`  
Compile the Javascript files to `build`
* `npm run dev`  
Compile javascript and deploy them to `$WORK_DIR` for hot reload
* `gradle test`

### Quickstart
1. Configure environment for development
1. Shut down the PT process
1. MacOSX: ```mkdir /opt && sudo chown -R `whoami` /opt```
1. `pt upgrade`
1. `cd /opt/Papertrail`
1. `./run.sh`

### Steps to deploy the project to local PaperTrail:
1. Set your workdirectory `export WORK_DIR=/opt/Papertrail`
1. Get the project sourcecode: `git clone projectUrl`
1. Navigate to project dir: `cd clientProject`
1. `gradle setup`
1. `gradle install`
1. `npm run setup`
1. Create a deployment package: `gradle upgrade`
1. Deploy it (be sure to have PT running at this step): `pt deploy build/distributions/*-upgrade.zip`. Check the PT log for errors and make sure there are none.
