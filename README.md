<img src="https://user-images.githubusercontent.com/9434884/43697219-3cb4ef3a-9975-11e8-9a9c-73f4f537442d.png" alt="Sentinel Logo" width="50%">

## 介绍

1. 网关流控规则持久化 Nacos
2. 微服务流控规则持久化 Nacos

## 主要修改内容

1. 在 pom.xml 文件中去掉 test scope 注释
2. 创建 Naocs 配置及 NacosConfigService
3. 实现 DynamicRulePublisher 和 DynamicRuleProvider 接口完成配置的持久化和远程加载
4. 修改 FlowControllerV2
5. 修改前端“流控规则”路由配置
6.  修改前端“簇点链路”中流控配置的接口
7. 模仿以上步骤修改 GatewayFlowRuleController



## 参考内容

https://www.cnblogs.com/bigcoder84/p/18250563



