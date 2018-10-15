Welcome to the adam_asyn wiki!
adam_asyn是个可以支持全异步流程处理的框架，参考RXjava模式，支持多种分布式事务，让你的项目能够高并发且支持事务的运转起来，目前只是支持java版本且基于spring-4.2.0.RELEASE以上版本

测试用例spring-boot搭建的地址：https://github.com/vipadsteam/adam_mvc_test_demo

A>分布式事务使用基于Base理论，支持TCC、Best Efforts 1PC模式，可以使用doService、doSuccess、doFail、doComplete实现大并发场景下事务处理

B>基于专家领域模型思想（DDD\CQRS）及RXjava思想的一种实现

C>日志打印收集基于ThreadLocal能在大并发场景下支持精准打印，分场景打印，有效解决大并发场景下日志的生成问题

D>各种小工具，如快速UUID生成，URLEncode等

E>可以嫁接在Spring MVC、 Dubbox、或者任何RPC框架上，很好地与C层剥离，无耦合

