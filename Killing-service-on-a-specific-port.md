Follow [this](https://stackoverflow.com/questions/42084188/kill-tomcat-service-running-on-any-port-windows) article on stackoverflow.

1) Go to (Open) Command Prompt (Press Window + R then type cmd Run this).

2) Run following commands

For all listening ports

`netstat -aon | find /i "listening"`

Apply port filter

`netstat -aon |find /i "listening" |find "9090"`

Finally with the PID we can run the following command to kill the process

3) Copy PID from result set

taskkill /F /PID
Ex: 
`taskkill /F /PID 15416`