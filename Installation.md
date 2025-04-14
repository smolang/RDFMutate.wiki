There are three options to get our tool running, depending on your preferences. 
1. Run the tool using the provided JAR.
1. Try the tool using docker.
1. Built the tool locally.

# Run the provided JAR
Get the most current version of RDFmutate from the [releases](https://github.com/Edkamb/OntoMutate/releases). The provided JAR is built for Java version 17. You can run the tool using the following command:
```
java -jar rdfmutate.jar --config=<configuration-file>
```
We are using logback as a logging framework and the default logging level is "info" (see [src/main/resources/logback.xml](https://github.com/Edkamb/OntoMutate/blob/master/src/main/resources/logback.xml)). If you want to change the logging level, you can provide your own logging configuration via a file by running the JAR as follows:
```
java -Dlogback.configurationFile="file:<log-config-file>" -jar rdfmutate.jar --config=<configuration-file>
```

# Run within the Docker Container
- build the docker image using the provided docker file
```
docker build -t onto-mutate .
```
- create a new container, where you can run the scripts in
```
docker run -it onto-mutate
```
- You can run the scripts in the container now
- To run the tool on inputs from your machine, you can use dockers `-v` option to connect your own volume to the container

# Built the Tool Locally
## Requirements
 - a Java installation is required (we built the tool with Java 17)
## Setup
Build the project using gradle wrapper by running
```
./gradlew build 
```
- The generated jar-file is located in the folder `build/libs`
- You are now able to run the scripts from your local folder.
