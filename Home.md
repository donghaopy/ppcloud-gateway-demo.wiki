# 使用细节
#### 1、设置属性
```java
HttpServletRequest request = ctx.getRequest();
if (StringUtils.isEmpty(version)) {
    ctx.set("error.code", "30008");
}
```

