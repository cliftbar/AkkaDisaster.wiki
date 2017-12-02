AkkaDisaster is the companion to [FlaPyDisaster](https://github.com/cliftbar/FlaPyDisaster), running the calculations using a scala/akka-http server.  The server is Dockerized as well, and support for Docker Swarm cluster is on the way.

# Setup
## Requirements
This is an sbt project, so Scala and [SBT](http://www.scala-sbt.org/) are the only prerequisites.

## Compile and Run
To compile, clone the github repo and run 
```
> sbt compile
```
This will download dependencies and compile the code.  To start the server, run
```
> sbt run
```

### Docker
To start the Docker container, run
```
> docker run -d -p 9001:9001 cliftbar/akkadisaster
```
Note that using the master or dev tag is suggested, latest may pull from any branch.
The DockerHub repo is [here](https://hub.docker.com/r/cliftbar/akkadisaster/).

### Configuration
By default, the server listens on port `9001` and listens on `0.0.0.0` (which allows external connections). To change these, update [application.conf](https://github.com/cliftbar/AkkaDisaster/blob/dev/src/main/resources/application.conf) with your desired values.