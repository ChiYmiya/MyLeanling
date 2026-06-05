# sql动态向数据库中增加或减少值的方法

## sql向目标加数据时的方法

```sql
"UPDATE customer SET custMoney = custMoney + " + money +" WHERE custNumber = ?"
```

## sql向目标减数据时的方法

```sql
"UPDATE customer SET custMoney = custMoney - " + money +" WHERE custNumber = ?"
```

**注：在拼接语句时需要注意拼接时中间的空格**