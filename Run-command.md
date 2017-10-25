```
# install maven
sudo apt-get install maven
# compile/package code
mvn clean
mvn install
```
`java -Duser.timezone=GMT -jar ./target/tweet-board-1.0-SNAPSHOT.jar  server ./configuration.yml`