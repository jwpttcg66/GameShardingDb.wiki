# 同步无缓存使用手册
## 注解讲解
1. DbOperation 数据存储操作insert，udapte等
## 使用方法
    Order order = new Order();
    order.setUserId(TestConstants.userId);
    order.setId((long) i);
    order.setStatus("测试插入" + i);
    orderService.insertOrder(order);