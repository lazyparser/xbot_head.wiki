- 首先按照ROS官网上的流程安装了ROSCore等基本套件；
- 确保自己把 `. /opt/ros/indigo/setup.sh` 这行配置放在 `~/.bashrc` 里；
- 开一个新的命令行，输入 `roscore`；
- `roslaunch rosbridge_server rosbridge_websocket.launch`；
- `netstat -tnlpu4` 看看有没有 9090 端口和 11311 端口侦听；

这个时候 9090 端口和 11311 端口都应该开始监听了。
