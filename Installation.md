There are three options to get our tool running, depending on your preferences. 
1. Run the tool using the provided JAR. (recommended method)
1. Try the tool using docker.
1. Built the tool locally.

# 1. Run the provided JAR
Get the most current version of RDFmutate from the [releases](https://github.com/Edkamb/OntoMutate/releases). The provided JAR is built for Java version 17. You can run the tool using the following command:
```
java -jar rdfmutate.jar --config=<configuration-file>
```
We are using logback as a logging framework and the default logging level is "info" (see [src/main/resources/logback.xml](https://github.com/Edkamb/OntoMutate/blob/master/src/main/resources/logback.xml)). If you want to change the logging level, you can provide your own logging configuration via a file by running the JAR as follows:
```
java -Dlogback.configurationFile=<logback-config-file> -jar rdfmutate.jar --config=<configuration-file>
```

# 2. Run within the Docker Container
- clone the repository
```
git clone https://github.com/Edkamb/OntoMutate.git
cd OntoMutate
```
- build the docker image using the provided docker file
```
docker build -t rdf-mutate .
```
- create a new container, where you can run the scripts in
```
docker run -it rdf-mutate
```
- You can run the scripts in the container now
  - `mutate.sh` calls the mutation generator (provide arguments as explained in "1. Run the provided JAR"
  - `test_system.sh` runs a test of the setup
- To run the tool on inputs from your machine, you can use dockers `-v` option to connect your own volume to the container

# 3. Build the Tool Locally
Instead of using a release, you can build the JAR-file yourself from the source code. 
## Requirements
 - a Java installation is required (we built the tool with Java 17)
## Setup
Build a JAR for the project using gradle wrapper by running
```
git clone https://github.com/Edkamb/OntoMutate.git
cd OntoMutate
./gradlew shadowJar
```
- The generated jar-file is located in the folder `build/libs` and has the name `rdfmutate-<version>.jar`
- You are now able to run the scripts from your local folder as described in "1. Run the Provided JAR".
