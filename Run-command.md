```
# install JDK
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java8-installer

# install maven
sudo apt-get install maven
# compile/package code
mvn clean
mvn install
```

### Run server (in tmux session)
`tmux new -s server`
`java -Duser.timezone=GMT -jar ./target/tweet-board-1.0-SNAPSHOT.jar  server ./configuration.yml`