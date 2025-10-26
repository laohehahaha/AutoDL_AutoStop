# AutoDL云服务器自动监控GPU运行停止的简单脚本
## 任务描述
监控AutoDL服务器的GPU是否处于空闲状态（如持续低于20%）。若GPU闲置超过一定时间后（如5min），通知微信，等待5min，自动关机，防止因忘关机导致浪费钱。（无卡模式不适用。）

## 监控运行
### 1.在wechat.py输入自己的微信key
- 获取key教程见：https://api.autodl.com/docs/msg/
- monitor.sh与wechat.py脚本文件夹同目录，打开终端
### 2.第一次输入
- chmod +x monitor.sh
- nohup ./monitor.sh > monitor.log 2>&1 &
### 3.每次开机监控输入
- nohup ./monitor.sh > monitor.log 2>&1 &
- 手机端Autodl微信公众号会收到提醒
 ## 取消进程的关机
- 查看进程： ps aux | grep 'monitor.sh'  或者  ps aux显示所有进程
- 关闭进程： kill xxxx（进程数字）
- （tips：autodl里面似乎只要有关shutdown指令输入就会立刻关机，建议以取消进程方式避免关机）
