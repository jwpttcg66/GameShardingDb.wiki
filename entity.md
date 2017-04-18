# 存储实体
## 注解讲解
1. EntitySave   对象需要存储
2. FieldSave  字段映射到数据库
3. DbMapper  对象存储到mybatis的映射

### 代码使用

`
@EntitySave
@DbMapper(mapper = MoreOrderMapper.class)
public class MoreOrder  extends BaseLongIDEntity implements RedisListInterface{


    @FieldSave
    private String status;

    /**
     * @return status
     */
    public String getStatus() {
        return status;
    }

    /**
     * @param status
     */
    @MethodSaveProxy(proxy="status")
    public void setStatus(String status) {
        this.status = status;
    }

    @Override
    public String getShardingKey() {
        return String.valueOf(getUserId());
    }

    @Override
    public String getSubUniqueKey() {
        return String.valueOf(getId());
    }

    @Override
    public String getRedisKeyEnumString() {
        return "mod#";
    }
}
`