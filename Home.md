# Welcome to the GameShardingDb wiki!
基于spring-sharding-mybaits集成redis缓存的游戏分布式存储框架.支持将对象序列化到队列里，异步存储。 使用spring集成mybatis3垂直和水平分库mysql.使用模版编程，采用代理模式,采集变化的字段，自动完成拼写sql,降低数据库落地难度
集成Mybatis-PageHelper分页,大数据量可以分批查询。提升查询速度

# 使用手册
## 存储实体使用
* [实体](https://github.com/jwpttcg66/GameShardingDb/wiki/entity)
* [代理实体](https://github.com/jwpttcg66/GameShardingDb/wiki/proxyentity)
## 存储服务使用
* [同步无缓存使用](https://github.com/jwpttcg66/GameShardingDb/wiki/synuse)
* [同步缓存使用](https://github.com/jwpttcg66/GameShardingDb/wiki/synCacheUse)
* [异步缓存使用](https://github.com/jwpttcg66/GameShardingDb/wiki/asyncCacheUse)
## 压力测试
* [同步无缓存使用](https://github.com/jwpttcg66/GameShardingDb/wiki/tps)

