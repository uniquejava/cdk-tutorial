# 0100 AWS CDK 是什么

## 这套教程的目标

这套教程不是为了把 AWS CDK 讲得面面俱到，而是为了让你尽快具备下面这几个能力：

1. 看懂一个基础 CDK 项目的结构。
2. 知道 `App`、`Stack`、`Construct` 分别是什么。
3. 知道 `L1 / L2 / L3 constructs` 的区别，并且都亲手用一遍。
4. 看懂一个真实的 AgentCore CDK 项目大概在做什么。
5. 以后再去读复杂项目时，至少知道自己在看哪一层抽象。

## CDK 到底解决什么问题

AWS CDK 的核心思路是：

- 你不用手写很长的 CloudFormation YAML。
- 你改用 TypeScript、Python、Java、C# 这类编程语言来描述 AWS 资源。
- CDK 最终会把这些代码转换成 CloudFormation 模板，再由 AWS 去部署。

所以你写的不是“直接调用 AWS API 的脚本”，而是“基础设施的声明式代码”。

可以把它理解成：

- 你写的是“我想要哪些资源，以及它们之间怎么连接”。
- CDK 帮你翻译成 AWS 能执行的部署模板。

## 你在 CDK 里最常见的三个对象

### 1. Construct

`Construct` 是 CDK 里最核心的概念。

它表示一个“可复用的基础设施部件”。

这个部件可以很小：

- 一个 S3 Bucket
- 一个 IAM Role
- 一个 Lambda Function

也可以很大：

- 一套“静态网站 + CDN + DNS”
- 一套“应用服务 + 数据库 + 监控”
- 一个完整的 AgentCore 应用

### 2. Stack

`Stack` 可以理解成一组资源的部署单元。

最终 AWS 会把它变成一个 CloudFormation Stack。

通常你会把逻辑上相关的资源放进同一个 `Stack` 里，比如：

- 一个应用后端栈
- 一个网络栈
- 一个监控栈

### 3. App

`App` 是 CDK 程序的最外层入口。

它负责创建一个或多个 `Stack`。你可以把它理解成“整个 CDK 应用的根”。

## L1 / L2 / L3 是什么

这里先给直觉，第三章再展开。

### L1

最贴近 CloudFormation 原始资源。

特点：

- 名字通常以 `Cfn` 开头
- 参数几乎和 CloudFormation 一一对应
- 最灵活，但也最啰嗦

例子：

```ts
new s3.CfnBucket(this, 'MyBucket', {
  bucketName: 'my-demo-bucket',
});
```

### L2

AWS CDK 提供的更高层封装。

特点：

- API 更友好
- 默认值更合理
- 常见操作更方便

例子：

```ts
new s3.Bucket(this, 'MyBucket', {
  versioned: true,
  encryption: s3.BucketEncryption.S3_MANAGED,
});
```

### L3

再往上一层的“模式化封装”或“领域封装”。

特点：

- 不只是一个原子资源
- 往往把多种资源组合起来
- 更贴近业务场景

例子：

- 一个“网站托管” construct
- 一个“服务 + 日志 + 监控” construct
- AgentCore 里的 `AgentCoreApplication`

## 这和你的 AgentCore 项目有什么关系

你提到的参考目录是：

`my-platform-agents/agentcore/cdk`

那个项目的核心特点是：

- 入口代码创建 `App`
- `App` 里按部署目标创建 `Stack`
- `Stack` 里又创建 `@aws/agentcore-cdk` 提供的 L3 constructs

也就是说，那个项目本身没有把所有底层资源都铺开写出来，而是站在更高一层抽象上使用 AgentCore 官方提供的 construct。

这是很常见的工程化写法，但前提是你先知道 CDK 的基础层长什么样。

## 学习方式建议

读这套教程时，不要试图一次记住所有语法。重点是每章都回答一个问题：

1. 这一层对象是干什么的？
2. 它跟上一层是什么关系？
3. 它最后会在 AWS 里变成什么？

如果这三个问题你都能答出来，后面看复杂项目时就不会完全迷路。

## 下一章做什么

下一章我们先不碰 AgentCore，先创建一个最小 CDK 项目，跑通下面这条链路：

`写 TypeScript -> cdk synth -> 看模板 -> cdk diff -> cdk deploy`
