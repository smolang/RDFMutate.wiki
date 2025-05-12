There are three options to get RDFmutate running, depending on your preferences. 
1. Run RDFmutate using the provided JAR. (recommended method)
1. Build RDFmutate locally.
1. Run RDFmutate using Docker.

# 1. Run the provided JAR
Get the newst version of RDFmutate from the [releases](https://github.com/smolang/RDFMutate/releases). The provided JAR is built for Java version 17. 

# 3. Build RDFmutate Locally
Instead of using a release, you can build the JAR-file yourself from the source code. 
## Requirements
 - a Java installation is required (we built RDFmutate with Java 17)
## Build Instructions
Build a JAR file for the project using the gradle wrapper by running
```
git clone https://github.com/smolang/RDFMutate.git
cd RDFMutate
./gradlew shadowJar
```
- The generated JAR file is located in the folder `build/libs` and has the name `rdfmutate-<version>.jar`

# 3. Run RDFmutate within the Docker Container
- clone the repository
```
git clone https://github.com/smolang/RDFMutate.git
cd RDFMutate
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
  - The directory `/RDFmutate/build/libs` contains the JAR file `rdfmutate-<version>.jar`
- Alternatively, there are two scripts that directly call the RDFmutate:
  - `mutate.sh` calls the mutation generator (provide arguments as explained in "1. Run the provided JAR"
  - `test_system.sh` runs a test of the setup
- To run RDFmutate on inputs from your machine, you can use dockers `-v` option to connect your own volume to the container
