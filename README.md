# 自动监控GPU运行停止的简单脚本
## 任务描述
监控AutoDL服务器的GPU是否处于空闲状态（如持续低于20%）。若GPU闲置超过一定时间后（如5min），通知微信，等待5min，自动关机，防止因忘关机导致浪费钱。

## 运行
chmod +x monitor.sh
nohup ./monitor.sh > monitor.log 2>&1 &

