# 压力测试
## 填充测试环境
修改TestConstants下saveSize为500000
执行com.snowcattle.game.db.service.jdbc.test.tps.singleThread.JdbcTest的main函数，插入测试数据
## 单进程测试
### 普通插入
修改TestConstants下saveSize
com.snowcattle.game.db.service.jdbc.test.tps.singleThread.jdbcTest的main函数 
### 批量插入
com.snowcattle.game.db.service.jdbc.test.tps.singleThread.JdbcBatchOriginTest的main函数 

## 多线程测试
### 普通插入
修改TestConstants下saveSize
com.snowcattle.game.db.service.jdbc.test.tps.mutilthread.sync.NoCacheTest的main函数 
### 同步缓存插入
修改TestConstants下saveSize
com.snowcattle.game.db.service.jdbc.test.tps.mutilthread.sync.CacheTest的main函数 
### 异步缓存插入
com.snowcattle.game.db.service.jdbc.test.tps.mutilthread.async.AsyncCacheTest的main函数
