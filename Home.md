Welcome to the RPC wiki!
### Hessian
hessian-server 可以使用 jetty:run 默认端口为 8086
hessian-consumer 里面包含测试方法,可以直接调用

### httpinvoker
httpinvoker-provider 可以使用 jetty:run 默认端口 8086
httpinvoker-consumer 可以使用 jetty:run 默认端口 8085,访问 http://localhost:8085/httpinvoker-consumer/home

### rmi
rmi server 默认 1099 为注册端口,通信端口是随机的,可以指定如本文是1100,位于 com.bestcxx.stu.rpc.rmi.bean.RpcBean.rmiExporter()
 server 启动方式为启动 main 方法 com.bestcxx.stu.rpc.rmi.bean.MainClass

rmi consumer 启动 web 项目,默认启动端口为 8085,本地访问路径为 http://localhost:8085/consumer/home ,客户端底层配置访问服务端的注册端口1099