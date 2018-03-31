通常情况下，
把API直接暴露出去是风险很大的，
不说别的，直接被机器攻击就喝一壶的。
那么一般来说，
对API要划分出一定的权限级别，
然后做一个用户的鉴权，
依据鉴权结果给予用户开放对应的API。
目前，比较主流的方案有几种:
## 1、用户名和密码鉴权，使用Session保存用户鉴权结果。
## 2、使用OAuth进行鉴权（其实OAuth也是一种基于Token的鉴权，只是没有规定Token的生成方式）
## 3、自行采用Token进行鉴权
第一种就不介绍了，由于依赖Session来维护状态，也不太适合移动时代，新的项目就不要采用了。
第二种OAuth的方案和JWT都是基于Token的，但OAuth其实对于不做开放平台的公司有些过于复杂。
所以咱们项目暂定使用JWT用来前后端授权。

### 相关JWT链接：
https://www.jianshu.com/p/bc8d48842eea

介绍一下登陆过程：

1、拿到传入JSON，解析用户名密码 - JWTLoginFilter 类 attemptAuthentication 方法

2、自定义身份认证验证组件，进行身份认证 - CustomAuthenticationProvider 类 authenticate 方法

3、验证成功 - JWTLoginFilter 类 successfulAuthentication 方法

4、生成JWT - TokenAuthenticationService 类 addAuthentication方法

生成JWT后跳转main页面，保存JWT到cookie，方便之后每次ajax请求都携带此token即JWT

访问资源时，具体过程：

1、接到请求进行拦截 - JWTAuthenticationFilter 中的方法

2、验证JWT - TokenAuthenticationService 类 getAuthentication 方法

3、访问Controller

代码已上传

todo：
1、保存jwt入redis而不是mysql
2、antd系统管理页面分离