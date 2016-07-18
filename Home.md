# Welcome to the syntactic-library wiki

The syntactic-library wiki is a collection of webpages that can be modified by contributors who has been given access to it,
used to facilitate a platform to learn in valuable collaborative way that should provide you with knowledge base required for this probject, please also considere this as ongoing resources.

# Knowledge Base

- [Package the app using maven](https://github.com/benhallouk/syntactic-library/wiki#package-the-app-using-maven)
- [Building and using docker image](https://github.com/benhallouk/syntactic-library/wiki#building-docker-image)
- [Code coverage submission](https://github.com/benhallouk/syntactic-library/wiki#code-coverage-submission)
- [Deployment to Heroku](https://github.com/benhallouk/syntactic-library/wiki#deployment-to-heroku)
- [Deployment to Openshift](https://github.com/benhallouk/syntactic-library/wiki#deployment-to-openshift)


***


### Required depandancies:

- [Maven](https://maven.apache.org/install.html)
- [Node](https://nodejs.org/en/)
- [Install the UI dependencies](https://github.com/benhallouk/syntactic-library#install-node-and-angular-dependencies)

### Package the app using Maven

[First check if you have all the required dependancies](https://github.com/benhallouk/syntactic-library/wiki#required-depandancies)


If you have all the dependancies, then you just need to **clean** and **build the UI** and transpile all typescript and sass run the command:

```sh
mvn clean
cd src\main\resources\UI
npm run build
```

Then you can run maven commands from the **root** to package the application

```sh
cd ..\..\..\..
mvn package
```

The jar file **syntactic-library-x.x.x.jar** should be created in the **target** folder

### Building Docker Image

If you need to install and get started with docker follow this instruction: [Getting started with docker](https://docs.docker.com/)

To **package** and build the **docker image**, [check if you have all the dependancies](https://github.com/benhallouk/syntactic-library/wiki#to-package-the-app-you-will-need), if you have run the commands:

```sh
mvn clean
cd src\main\resources\UI
npm run build
cd ..\..\..\..
mvn package docker:build
```

This commands will ensure that you start with a **clean** build, then the **UI will be built** and finnally the app will be **packaged** and **docker image** will be built in the location springio/syntactic-library

To run the application in a **docker container** build from the image use the following command

```
docker run -p xxxx:8181 -t springio/syntactic-library
```

If you already package the application and want to build the image **manually** without using the docker plugin of maven, run the following command

```sh
docker build -t springio/syntactic-library .
```

To get the docker machine **IP** (will be needed to request the app), run the command

```sh
docker-machine ip default
```

If everything run succesfully open the **browser** using the **machine IP** and the given **port**

If you run into build failliure you may need to set the machine **enviroment**, run the following commands:

```sh
docker-machine env default
```

If this did not help try to **restart** the docker machine, run the following commands:

```sh
docker-machine stop default
docker-machine start default
```

To check the list of up and running docker **containers**, run the command:

```sh
docker ps
```

To stop a docker container, run the command while **'xxxxxxxx'** is the container id:

```sh
docker stop xxxxxxxx
```

To remove a docker container, run the command while **'xxxxxxxx'** is the container id:

```sh
docker rm xxxxxxxx
```

### Code Coverage Submission

[First check if you have all the required dependancies](https://github.com/benhallouk/syntactic-library/wiki#required-depandancies)

To  **submit the coverage** to [coveralls](https://coveralls.io), you will need a **repo token value**, we provide the token to our key contributors only, if you have it run the command bellow for submession and ensure your put the right **token**:

```sh
mvn -DrepoToken=repoTokenValue clean cobertura:cobertura coveralls:report 
``` 

### Deployment to Heroku

[First check if you have all the required dependancies](https://github.com/benhallouk/syntactic-library/wiki#required-depandancies)

You will need:
- [Heroku Toolbelt](https://toolbelt.heroku.com)
- [To be authenticated](https://devcenter.heroku.com/articles/authentication)

To deploy **manually** the packaged jar file to [Heroku](https://www.heroku.com/), first you need to install the **deploy plugin** with following commands:

```sh
heroku plugins:install https://github.com/heroku/heroku-deploy
```

Now you are ready to deploy, just run the command bellow with the right **version**:

```sh
heroku deploy:jar --jar target/syntactic-library-x.x.x.jar --app syntactic-library
```

[Read more about cloud deployment for spring boot](http://docs.spring.io/spring-boot/docs/current/reference/html/cloud-deployment.html)

### Deployment to Openshift

You will need:
- [Openshift Client Tool rhc](https://developers.openshift.com/getting-started/index.html)
- [To have an account](https://www.openshift.com/app/account/new)

**Step 1**: Create DIY application

To create the syntactic-library application using client tools, type the following command:

    rhc app create syntactic diy-0.1

This command creates an application *syntactic* using *DIY* cartridge and clones the repository to *syntactic* directory.

**Step 2**: Add PostgreSQL cartridge to application

The application we are creating will use h2 database but if you wish to use PostgreSQL database, you need to add the appropriate cartridge to the application using this command:

	rhc cartridge add postgresql-9.2 --app syntactic

After creating the cartridge, it is possible to check its status with the following command:

    rhc cartridge status postgresql-9.2 --app syntactic

**Step 3**: Delete the default template application source code, this files are not use and can be freely removed:

    git rm -rf .openshift README.md diy misc

Commit your changes:

    git commit -am "Removed template application source code"

**Step 4**: Pull Source code from syntactic library repo GitHub

    git remote add upstream https://github.com/benhallouk/syntactic-library.git
    git pull -s recursive -X theirs upstream master

**Step 5**: Push changes

The code is ready to be pushed:

	git push

The initial deployment (build and application startup) will take some time (up to several minutes). Subsequent deployments are a bit faster, although starting Spring Boot application may take even more than 2 minutes on small Gear:

	Tomcat started on port(s): 8181/http
	Started Application in XXX.XX seconds

You can now browse to: http://syntactic-{namespace}.rhcloud.com and you should see the application