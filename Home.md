# 使用细节
#### 1、设置属性
```java
//错误捕获写入context种
HttpServletRequest request = ctx.getRequest();
if (StringUtils.isEmpty(version)) {
    ctx.set("error.code", "30008");
}
log.info(String.format("%s request to %s", request.getMethod(), request.getRequestURL().toString()));
log.info(String.format("LocalAddr: %s", request.getLocalAddr()));
log.info(String.format("LocalName: %s", request.getLocalName()));
log.info(String.format("LocalPort: %s", request.getLocalPort()));
log.info(String.format("RemoteAddr: %s", request.getRemoteAddr()));
log.info(String.format("RemoteHost: %s", request.getRemoteHost()));
log.info(String.format("RemotePort: %s", request.getRemotePort()));
Enumeration<String> names = request.getHeaderNames();
while (names.hasMoreElements()) {
    log.info(String.format("header value: %s", request.getHeader(names.nextElement())));
}		
```

