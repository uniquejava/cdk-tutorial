# 0300 一次性理解 L1 / L2 / L3 Constructs

这一章是整套教程里最重要的一章。

如果这一章吃透了，你以后看到复杂 CDK 项目时，就知道作者是在“自己拼底层资源”，还是“调用高级封装”。

## 先把术语说准

在 AWS CDK 里，更准确的说法是：

- `L1 construct`
- `L2 construct`
- `L3 construct`

不是 `struct`，而是 `construct`。

## 三层分别是什么

### L1：最接近 CloudFormation

L1 construct 由 CDK 根据 CloudFormation 资源规范自动生成。

常见特征：

- 类名以 `Cfn` 开头
- 属性名和 CloudFormation 很接近
- 你能控制更多细节
- 但你要自己处理很多低层配置

例子：

```ts
import * as s3 from 'aws-cdk-lib/aws-s3';

new s3.CfnBucket(this, 'BucketL1', {
  bucketName: 'demo-l1-bucket',
  versioningConfiguration: {
    status: 'Enabled',
  },
});
```

### L2：更像“开发者友好的 AWS 资源对象”

L2 construct 是 CDK 团队手工封装的高级 API。

常见特征：

- API 更符合编程习惯
- 类型提示更友好
- 默认行为更合理
- 常见能力会封装成方法

例子：

```ts
import * as s3 from 'aws-cdk-lib/aws-s3';

new s3.Bucket(this, 'BucketL2', {
  versioned: true,
  encryption: s3.BucketEncryption.S3_MANAGED,
});
```

### L3：面向场景的组合构件

L3 construct 通常不是“一个 AWS 原子资源”，而是“一套能完成某种场景的资源组合”。

它可能由下面这些东西拼起来：

- 多个 L2
- 少量 L1
- 一些默认策略和约束

例子：

- `ecs_patterns.ApplicationLoadBalancedFargateService`
- 一个团队自己封装的 `WebsiteConstruct`
- AgentCore 提供的 `AgentCoreApplication`

## 同一个目标，三层怎么写

我们假设目标是：创建一个“适合应用使用的 S3 Bucket”。

### 写法一：L1

```ts
new s3.CfnBucket(this, 'BucketL1', {
  bucketName: 'demo-l1-bucket',
  versioningConfiguration: {
    status: 'Enabled',
  },
});
```

感受：

- 很直白
- 很接近 CloudFormation
- 但没有太多“开发者友好”的抽象

### 写法二：L2

```ts
new s3.Bucket(this, 'BucketL2', {
  versioned: true,
  encryption: s3.BucketEncryption.S3_MANAGED,
  blockPublicAccess: s3.BlockPublicAccess.BLOCK_ALL,
});
```

感受：

- 代码更短
- 语义更清晰
- 很多最佳实践更容易带上

### 写法三：L3

下面这个 L3 不是 AWS 官方内置的 S3 模式，而是你自己封装一个：

```ts
import * as cdk from 'aws-cdk-lib';
import * as s3 from 'aws-cdk-lib/aws-s3';
import { Construct } from 'constructs';

interface SecureBucketProps {
  bucketName?: string;
}

export class SecureBucket extends Construct {
  public readonly bucket: s3.Bucket;

  constructor(scope: Construct, id: string, props: SecureBucketProps = {}) {
    super(scope, id);

    this.bucket = new s3.Bucket(this, 'Resource', {
      bucketName: props.bucketName,
      versioned: true,
      encryption: s3.BucketEncryption.S3_MANAGED,
      blockPublicAccess: s3.BlockPublicAccess.BLOCK_ALL,
      removalPolicy: cdk.RemovalPolicy.RETAIN,
    });
  }
}
```

然后在 `Stack` 里这样用：

```ts
new SecureBucket(this, 'AppBucket', {
  bucketName: 'demo-l3-bucket',
});
```

这个 `SecureBucket` 就是一个典型的自定义 L3 construct。

## 三层的直观对比

### 你最关心的区别

L1 更像：

- “我知道底层 CloudFormation 怎么写，我要精确控制。”

L2 更像：

- “我想用一个 AWS 资源，但不想每次都和底层字段搏斗。”

L3 更像：

- “我不是只想要一个资源，我想要一个完整模式，并且最好默认就是团队认可的写法。”

## 什么时候用 L1

常见场景：

1. 某个 AWS 新特性刚发布，L2 还没跟上。
2. 你需要一个 L2 没暴露出来的底层字段。
3. 你在对照 CloudFormation 文档排查问题。

## 什么时候用 L2

这是大多数项目里的默认选择。

原因很现实：

- 开发效率高
- 可读性更好
- 类型系统更友好
- 更接近团队平时写代码的感觉

## 什么时候用 L3

当你发现下面这种重复开始出现时，就该考虑 L3 了：

- 每个服务都要建一套相似的 Bucket 配置
- 每个 Agent 都要建一套相似的 IAM、日志、环境变量
- 每个站点都要有一套相似的托管规则

L3 的意义不是“更高级就更好”，而是“把重复的基础设施模式固化下来”。

## AgentCore 项目里这三层怎么映射

你参考的项目里，最重要的代码是：

```ts
this.application = new AgentCoreApplication(this, 'Application', {
  spec,
});
```

还有：

```ts
new AgentCoreMcp(this, 'Mcp', {
  projectName: spec.name,
  mcpSpec,
  agentCoreApplication: this.application,
  credentials,
  projectTags: spec.tags,
});
```

这两个都是典型的 L3 constructs。

原因是它们并不是单个 AWS 资源，而是：

- 把 AgentCore 相关的一组基础设施模式封装起来
- 让你用更少的代码完成更复杂的部署

它们背后大概率还是会展开成很多底层资源，只是你在业务层不需要每次都手写。

## 初学者最容易踩的误区

### 误区 1：L1 才是“真正的 CDK”

不是。

L1 只是更贴近 CloudFormation。CDK 的价值之一，本来就是提供更高层抽象。

### 误区 2：L3 一定比 L2 好

也不是。

L3 的前提是封装得合理。如果封装过头，反而会让人看不清资源到底怎么组成。

### 误区 3：看不懂 L3 就去硬啃源码

效率通常不高。

更好的方式是：

1. 先知道它属于哪一层。
2. 先猜它大概封装了什么场景。
3. 再去看它的输入输出。
4. 最后再下钻到内部资源。

## 这一章结束后，你应该能回答的问题

1. 为什么 `CfnBucket` 和 `Bucket` 都存在？
2. 为什么团队会自己写一个 `SecureBucket`？
3. 为什么 AgentCore 项目里代码不多，但部署能力很强？

如果这三个问题你能顺着讲出来，后面阅读真实工程就有抓手了。

## 下一章做什么

下一章我们把 `App`、`Stack`、`Construct` 和 `synth / diff / deploy` 串起来，理解 CDK 程序到底是怎么跑完一生的。
