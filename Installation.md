There are three options to get our tool running. 
1. Run the tool using the provided JAR.
1. Try the tool using docker.
1. You can run everything locally.

# Run the provided JAR

# Run Docker Container
- build the docker image using the provided docker file
```
docker build -t onto-mutate .
```
- create a new container, where you can run the scripts in
```
docker run -it onto-mutate
```
- You can run the scripts in the container now

# Built the tool
## Requirements
 - a Java installation is required (we built the tool with Java 17)
## Setup
Build the project using gradle wrapper by running
```
./gradlew build 
```
- You are now able to run the scripts from your local folder.
