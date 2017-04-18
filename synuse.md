# 同步无缓存使用手册
## 注解讲解
1. DbOperation 数据存储操作insert，udapte等
## 使用方法
    MoreOrder proxyOrder = entityProxyFactory.createProxyEntity(moreOrder);
    proxyOrder.setStatus("dddd");
    proxyOrder.setUserId(TestConstants.userId);
    proxyOrder.setId(moreOrder.getId());
    updateList.add(proxyOrder);