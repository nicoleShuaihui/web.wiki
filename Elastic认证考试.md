Elastic认证考试

1、介绍

Elastic认证工程师，拥有构建完整的elasticsearch解决方案的技能，在3个小时内在多个elasticsearch集群实战完成了一套具有挑战性的任务

* 部署、配置和管理elasticsearch集群
* 将数据索引到这些集群中
* 查询和分析索引数据的能力

有证书和徽章，medcl大神、wood大叔、魏斌、IBM

全是上机、10个大题、

1、大纲地址

考试版本7.2

开考前48小时可以更改或取消

3个工作日内

授予访问elastic文档的权限、多熟练都不为过、不要问考试负责人是否有权访问文档。

稳当的VPN，建议买香港线路、美国线路多方向、屏幕共享的插件innovative exams screensharing plugin

centos7.X虚拟机



2、答疑

2、问题

3、资源

4、方法论

5、知识点串讲

6、指南

考试出现的问题

- 基础security模块和RBAC、
- 集群管理把不是green的分片弄green（改副本数）、
- hot/warm集群架构（相当于索引级别分片分配，官方叫法routing）、
- 实例级别的分片分配（一个elasticsearch进程一个实例）、
- reindex+script、
- snapshot、
- update_by_query+pipeline、
- ingest、
- template、
- 自定义分析（custom analysis，要搞清楚文本分词、文本过滤、字符过滤的功能）、
- mapping（根据条件设定数据类型）、
- 分页查询、highlight（自定义高亮标签）、排序、
- 聚合的三种方式。