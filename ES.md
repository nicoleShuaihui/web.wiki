# es实例创建不出来排查步骤
## 一、ces集群自身层面
1、 查看machine状态

>  curl localhost:5100/search/machines | python -m json.tool


 2、 检查集群是否正常
>  curl localhost:5100/search/clusters |  python -m json.tool

3、 检查集群是否正常
去/data1/containers目录下看下生成的目录个数

检查一下真实的es实例个数是否和 ces的元数据中集群个数一致

4、 查看磁盘是否爆满
> df -h
5、 查看cgroup
> ll /sys/fs/cgroup
确认cgroup目录本身以及目录下文件均为c_log权限，如果不是授权命令如下

> find /sys/fs/cgroup/* -maxdepth 0 -type d | xargs chown -R -hR c_log:c_log && find /sys/fs/cgroup/* -maxdepth 0 -type d | xargs chmod 755


如果说只有部分节点的cgroup不正确，可以尝试重启下机器（一台一台重启）
需要考虑下和ces混部的组件都有哪些，重启是否有影响

 6、 手动创建集群测试
其中region_id，set_id，node_num需要根据现场情况修改，通过查看machine可以找到。
5.X，6.X版本的es实例用下面指令创建
```
curl localhost:5100/cluster/create -d '{
    "cluster_name": "test_cluster1",
    "region_id": 10001,
    "set_id": 1,
    "version": "50604.20180509.664",
    "node_num": 3,
    "node_resource": {"cpu":2,"memory":2048,"disk":20000, "disk_type": "PCIE_SSD"},
    "cluster_type": "ctsdb",
    "is_private": true,
    "auth_disable" : true
}'
```
7.X版本的es实例用下面指令创建（指令问题创建出来的cluster_name会和指令中写的不一致）
```
curl localhost:5100/cluster/create -d '{
  "cluster_name": "clog_test2",
  "operator": "test",
  "version": "70501.20200109.ces66bfb173",
  "cluster_type": "clog",
  "appid": 12211,
  "label": "",
  "is_private": true,
  "auto_name": false,
  "es_config": {
    "auth.disable": "true"
  },
  "node_groups": [
    {
      "region_id": 50000001,
      "set_id": 50010001,
      "temperature": "hot",
      "type": 7,
      "node_num": 6,
      "capacity": {
        "cpu": 2,
        "memory": 4000,
        "disk": 1000,
        "disk_type": "PCIE_SSD"
      }
    }
  ]
}'
```

如果创建集群成功，则说明不是ces自己的问题，是TCS管控层问题。
如果创建不成功，记录job id，使用下面指令查看任务报错
```
curl --silent localhost:5100/search/jobs -d '{
  "job_id": 1617272647000072809
}' | python -m json.tool 
```


如果创建成功，想删除集群，可以用下面的指令删除
> curl localhost:5100/cluster/destroy -d '{"cluster_name": "test_cluster1"}'

7、 查看agent日志

> 日志目录：/data/c_log/repository/agent/log/agent.log
> 重启指令：cd /data/c_log/repository/agent；sh control.sh restart

 8、 查看master日志

> 日志目录：/data/c_log/repository/master/log/master.log
> 重启指令：cd /data/c_log/repository/master；sh control.sh restart

 9、 查看es包是否缺少

> cd  /data/c_log/repository/elasticsearch

10、查看实例是否生成目录
> cd /data1/containers，查看目录下是否有新实例生成
11、查看失败实例
```
cd /data1/trash
进入具体失败实例目录查看报错日志
```
12、实例成功后检查
 1 查看集群状态
> green代表正常，yellow代表可用，但是有些副本不正常，red代表某些索引不可用
需要注意的项是:
```
status:确保集群状态为green
initializing_shards：正在分配的分片数，正常情况下为0，看这个值是否有变化
unassigned_shards：未分片的分片书，这里不为0的时候集群就不正常了
active_shards_percent_as_number：正常情况下为100%
curl -XGET http://localhost:9200/_cluster/health\?pretty
```

 2 查看集群JVM内存大小

如果超过80%，则集群写入会不正常。

> curl -XGET http://${es_host}:9200/_nodes/stats/jvm?pretty | grep heap_used_percent

 3 查看集群空间大小是否足够。
> curl http://${es_host}:9200/_cat/allocation?v



