Tmux is used extensively in the production environment. There are three tmux sessions relevant:

1. *redis*
  This session is used to run the redis-server command. (this info is obsolete it is simply now run in daemonized mode)
2. *redis-console*
  This session is used to run the redis-console command, it serves as a console to check the status of the running redis instance and to run ad-hoc queries if needed (but not recommended!)
3. *server*
  This session has the java server running in it. 



Tmux cheat sheet 
https://gist.github.com/MohamedAlaa/2961058