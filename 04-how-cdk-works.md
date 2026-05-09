# 0400 理解 App、Stack、Construct、Synth、Diff、Deploy

这一章的目标是把 CDK 的运行过程串起来。很多初学者不是不会写代码，而是不知道“这段代码最终怎么变成 AWS 资源”。

## 先看整体链路

你可以把一次 CDK 部署理解成下面这条链路：

```text
TypeScript 代码
  -> 创建 App
  -> App 创建一个或多个 Stack
  -> Stack 里创建很多 Construct
  -> CDK synth 生成 CloudFormation 模板
  -> CloudFormation 创建或更新 AWS 资源
```

这条链路是你阅读所有 CDK 项目的主线。

## App 是根节点

典型代码：

```ts
const app = new cdk.App();
new DemoStack(app, 'DemoStack');
```

可以把 `App` 理解成“整个 CDK 程序的根容器”。

它本身通常不放业务资源，它负责：

- 承载所有 stacks
- 作为 synth 的起点

## Stack 是部署边界

典型代码：

```ts
export class DemoStack extends cdk.Stack {
  constructor(scope: Construct, id: string, props?: cdk.StackProps) {
    super(scope, id, props);

    new s3.Bucket(this, 'Bucket');
  }
}
```

这里的重点是：

- `Stack` 会被合成为一个 CloudFormation Stack
- Stack 内的资源会一起参与部署

你可以把它理解成“部署和变更管理的边界”。

## Construct 是组成 Stack 的积木

在一个 `Stack` 里面，你会不断创建 construct：

```ts
new s3.Bucket(this, 'Bucket');
new lambda.Function(this, 'Fn', { ... });
new sqs.Queue(this, 'Queue');
```

这些 construct 会形成一棵树：

- `App` 在最上层
- `Stack` 是下一层
- 各种资源或自定义 construct 再往下挂

CDK 内部很多逻辑，本质上都在处理这棵 construct tree。

## synth 到底做了什么

执行：

```bash
npx cdk synth
```

它不会直接在 AWS 创建资源。

它做的是：

- 执行你的 CDK 程序
- 把 construct tree 转成 CloudFormation 模板
- 输出到 `cdk.out/` 目录和终端

所以 `synth` 更像“编译基础设施”。

## diff 为什么很重要

执行：

```bash
npx cdk diff
```

它会比较：

- 当前代码 synth 出来的模板
- 当前 AWS 已部署 stack 的状态

然后告诉你差异是什么。

这个命令在真实工程里很重要，因为它能帮你提前发现：

- 会新增哪些资源
- 会修改哪些属性
- 会不会删除资源

## deploy 最终是谁在干活

执行：

```bash
npx cdk deploy
```

真正负责落地资源的不是 CDK CLI 本身，而是 CloudFormation。

CDK CLI 更像：

- 帮你 synth
- 帮你上传模板和资产
- 帮你触发 CloudFormation 更新

真正的状态管理、回滚、变更集，都还是 CloudFormation 在负责。

## 一个最小心智模型

你可以一直用这个简化模型：

- `Construct` 是积木
- `Stack` 是装积木的部署盒子
- `App` 是装多个盒子的总入口
- `synth` 是把代码翻译成模板
- `deploy` 是让 CloudFormation 执行模板

只要这个心智模型不丢，你读大多数 CDK 项目都不会彻底失去方向。

## 再看一个稍微真实一点的例子

```ts
const app = new cdk.App();

new NetworkStack(app, 'NetworkStack');
new ServiceStack(app, 'ServiceStack');
```

这个结构说明：

- 一个 App 可以有多个 Stack
- 你可以按职责拆分部署单元

比如：

- `NetworkStack` 负责 VPC
- `ServiceStack` 负责 Lambda、SQS、DynamoDB

## 为什么很多项目喜欢把逻辑写进 lib/

因为 `bin/` 通常只负责装配：

- 创建 `App`
- 读取上下文或配置
- 决定创建哪些 stacks

而真正的资源定义、自定义 construct、复用逻辑，通常写在 `lib/` 里。

这也是你后面看 AgentCore 参考项目时会看到的组织方式。

## 你现在看复杂项目时的阅读顺序

以后碰到 CDK 工程，建议按这个顺序读：

1. 先看 `bin/` 入口。
2. 看它创建了哪些 `Stack`。
3. 进入 `lib/` 看每个 `Stack` 里用了哪些 construct。
4. 区分哪些是 L1/L2，哪些是团队自定义或第三方 L3。
5. 最后再看配置文件、上下文、测试。

这个顺序通常比“从一个巨大的 stack 文件头看到尾”更有效。

## 下一章做什么

下一章我们就按这个顺序，直接拆你提到的 AgentCore 参考项目，让它从“看起来有点复杂”变成“其实结构不算复杂，只是抽象层级更高”。
