Welcome to the eventMonitoring wiki!

# config details 

redis config in server(Deafult):
- Port           : 6379
- Config file    : /etc/redis/6379.conf 
- Log file       : /var/log/redis_6379.log (changed to : /home/ubuntu/redis/log/redis_6379.log for EC2)
- Data dir       : /var/lib/redis/6379
- Executable     : /usr/local/bin/redis-server
- Cli Executable : /usr/local/bin/redis-cli

java web server:
```
logging:
  level: INFO
  appenders:
    - type: file
      currentLogFilename: var/log/event-board.log
      threshold: ALL
      archive: true
      archivedLogFilenamePattern: var/log/event-board-%d.log
```