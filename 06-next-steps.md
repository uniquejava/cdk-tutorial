# 0600 下一步练习：把教程能力迁移到你的 AgentCore 项目

到这一章，你的目标已经不是“知道概念”，而是把概念迁移回真实项目。

## 先复盘你现在应该会什么

如果前五章都顺着读完，你现在应该已经能区分：

- 哪些代码是 `App` 入口
- 哪些代码是 `Stack`
- 哪些是普通资源 construct
- 哪些是高级 L3 construct

这已经足够支撑你开始读 AgentCore 项目。

## 推荐的练习顺序

### 练习 1：自己写一个最小 Stack

先不要碰 AgentCore。

自己写一个最小 CDK 项目，里面放：

- 一个 S3 Bucket
- 一个 SQS Queue
- 一个 Lambda Function
- 一个 `CfnOutput`

目标是让你对 “一个 stack 里有多个资源” 这件事完全不陌生。

### 练习 2：同一个资源分别用 L1 和 L2 写

建议挑一个简单资源，比如 S3 Bucket 或 SQS Queue。

你需要体会的不是“哪个更高级”，而是：

- L1 更接近底层字段
- L2 更像工程里日常会写的代码

### 练习 3：自己封一个很小的 L3

比如写一个 `SecureQueue`：

- 默认开启加密
- 默认开启 dead-letter queue
- 默认设置可见性超时

然后在 stack 里只写：

```ts
new SecureQueue(this, 'JobsQueue');
```

一旦你自己封过一个小 L3，就会更容易理解为什么 AgentCore 也会用 L3 来封装它的部署模式。

## 回到 AgentCore 项目时，怎么分层阅读

你可以把参考项目拆成三层：

### 第一层：标准 CDK 骨架

这里关注：

- `bin/cdk.ts`
- `lib/cdk-stack.ts`
- `package.json`

这一层回答的问题是：

- 项目怎么启动
- Stack 怎么创建
- 部署目标怎么传进来

### 第二层：AgentCore 项目配置

这里关注：

- `spec`
- `mcpSpec`
- `targets`
- `credentials`

这一层回答的问题是：

- 部署数据从哪里来
- 哪些配置会影响 Stack 行为

### 第三层：AgentCore L3 constructs

这里关注：

- `AgentCoreApplication`
- `AgentCoreMcp`

这一层回答的问题是：

- AgentCore 帮你封装了什么部署模式
- 你在项目里真正需要填写哪些输入

## 一个适合初学者的“读复杂项目”方法

不要试图一次看懂全部细节。建议采用三轮阅读：

### 第一轮：只看文件职责

你只回答：

- 哪个文件是入口
- 哪个文件是 stack
- 哪个文件是测试
- 哪个文件是配置

### 第二轮：只看数据流

你只回答：

- `spec` 从哪里来
- `targets` 从哪里来
- 它们怎么传给 `AgentCoreStack`
- `AgentCoreStack` 又怎么传给 L3 constructs

### 第三轮：只看一个 L3 的输入输出

你只挑一个，例如 `AgentCoreApplication`，回答：

- 它吃什么参数
- 它暴露什么属性
- 它在 stack 里扮演什么角色

这样拆开之后，复杂度会低很多。

## 一个很关键的心态

你现在不需要先懂 AgentCore 的全部领域细节，才配学 CDK。

更现实的顺序通常是：

1. 先懂 CDK 的基本骨架。
2. 再认识 L1/L2/L3 的抽象层。
3. 再把这些层映射到 AgentCore 项目。
4. 最后才逐步理解 AgentCore 业务本身。

这条路会顺很多。

## 你接下来可以继续做什么

如果你想把这套教程继续往前推进，比较自然的下一步有两条：

1. 写一个“迷你 AgentCore 风格”的 CDK 示例。
2. 直接对你的参考项目做逐文件中文注解版导读。

第一条偏练手，第二条偏读源码。

## 建议的下一次任务

比较适合接着做的是：

“基于这套教程，再给我做一个最小可运行的 CDK TypeScript 示例项目，里面同时演示 L1、L2、自定义 L3，并模拟一个简化版 AgentCore stack 结构。”

这样你就会从“读教程”进入“看代码 + 改代码”的阶段，学习会扎实很多。
