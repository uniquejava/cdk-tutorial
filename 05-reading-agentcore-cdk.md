# 0500 对照 AgentCore 项目理解真实 CDK 代码

这一章我们直接对照你提到的参考目录：

`my-platform-agents/agentcore/cdk`

目标不是把所有业务细节一次吃透，而是先看懂它的骨架。

## 先看这个项目的结构

参考目录里最关键的文件有这些：

- `bin/cdk.ts`
- `lib/cdk-stack.ts`
- `package.json`
- `README.md`
- `test/cdk.test.ts`

这其实是一个非常标准的 CDK TypeScript 工程结构。

## 第一步：看入口 bin/cdk.ts

入口文件做了几件事。

### 1. 读取配置

它先创建：

```ts
const configIO = new ConfigIO({ baseDir: configRoot });
```

然后读取：

```ts
const spec = await configIO.readProjectSpec();
const targets = await configIO.readAWSDeploymentTargets();
```

这说明这个工程不是把所有配置硬编码在 TypeScript 里，而是：

- 从 AgentCore 项目配置里读项目定义
- 从部署目标配置里读账号和区域

这是一种很典型的“代码 + 配置”分离方式。

### 2. 为每个 target 创建 stack

核心循环是：

```ts
for (const target of targets) {
  new AgentCoreStack(app, stackName, {
    spec,
    mcpSpec,
    credentials,
    env,
    description: `...`,
    tags: { ... },
  });
}
```

这段代码特别值得你记住。

它说明：

- 一个 `App` 里可以创建多个 `Stack`
- 每个部署目标对应一个 `Stack`
- 同一套逻辑可以部署到不同账号或区域

如果你以后在自己的项目里看到“dev / staging / prod”多环境，这种写法就很常见。

### 3. 最后 synth

入口结尾是：

```ts
app.synth();
```

这和前面教程讲的是同一条主线，没有特别神秘的地方。

## 第二步：看 lib/cdk-stack.ts

这个文件定义了：

```ts
export class AgentCoreStack extends Stack
```

也就是说，它是一个标准 CDK `Stack`。

但它本身很薄，只做了两件主要事情。

### 1. 创建 AgentCoreApplication

```ts
this.application = new AgentCoreApplication(this, 'Application', {
  spec,
});
```

这说明：

- `AgentCoreApplication` 是一个 construct
- 它接收项目 spec
- 它负责把 spec 翻译成一组 AgentCore 基础设施

从抽象层级上看，这明显是 L3。

### 2. 如果有 MCP 配置，再创建 AgentCoreMcp

```ts
new AgentCoreMcp(this, 'Mcp', {
  projectName: spec.name,
  mcpSpec,
  agentCoreApplication: this.application,
  credentials,
  projectTags: spec.tags,
});
```

这又是一个 L3 construct。

它的职责大概率是：

- 根据 MCP 相关配置创建网关或运行时资源
- 和前面的 `AgentCoreApplication` 连接起来

对初学者来说，这里最重要的不是每个参数的业务含义，而是先认出：

- 这是在 `Stack` 里装配两个高级 construct
- 复杂度被封装进了 `@aws/agentcore-cdk`

## 第三步：看 README.md

参考项目的 `README.md` 很明确地写了：

- 这是一个由 AgentCore CLI 管理的 CDK 项目
- `bin/cdk.ts` 是入口
- `lib/cdk-stack.ts` 是 stack 定义
- 平时常见命令是 `build / test / cdk synth / cdk deploy / cdk diff`

这说明它本质上仍然是标准 CDK，只是业务领域换成了 AgentCore。

## 第四步：看 package.json

依赖里最值得关注的是：

```json
{
  "dependencies": {
    "@aws/agentcore-cdk": "^0.1.0-alpha.19",
    "aws-cdk-lib": "^2.248.0",
    "constructs": "^10.0.0"
  }
}
```

这三项分别代表：

- `aws-cdk-lib`：CDK 核心库
- `constructs`：construct 基础类型
- `@aws/agentcore-cdk`：AgentCore 领域的高级封装

这个组合很能说明问题：项目真正特别的地方，不在 CDK 框架本身，而在 AgentCore 领域库。

## 第五步：看测试文件

测试里做的事情其实也很基础：

```ts
const app = new cdk.App();
const stack = new AgentCoreStack(app, 'TestStack', { ... });
const template = Template.fromStack(stack);
template.hasOutput('StackNameOutput', {
  Description: 'Name of the CloudFormation Stack',
});
```

这说明即使使用的是 L3 construct，CDK 项目仍然可以做标准的 template-level 测试。

## 现在把它翻译成人话

如果你要用最简短的话描述这个参考工程，可以这么说：

1. 它先从 AgentCore 配置读取项目定义和部署目标。
2. 然后为每个目标创建一个 CDK Stack。
3. 每个 Stack 里主要实例化 `AgentCoreApplication` 和可选的 `AgentCoreMcp`。
4. 最终由 CDK synth 成 CloudFormation，再部署到 AWS。

如果你能自己说出这四句话，说明你已经不是“完全看不懂”这个项目了。

## 你下一次读这个项目时该怎么看

建议按这个顺序继续深入：

1. 先弄清 `spec` 里有哪些字段。
2. 再看 `mcpSpec` 是从哪里来的。
3. 再看 `targets` 的结构是什么。
4. 最后如果还想深入，再去读 `@aws/agentcore-cdk` 提供的 L3 construct 文档或源码。

不要一上来就钻进 L3 内部，否则很容易在领域细节里迷路。

## 一个非常实用的阅读原则

看到 L3 construct 时，优先问三个问题：

1. 它的输入是什么？
2. 它的输出或对外暴露属性是什么？
3. 它代表的业务场景是什么？

这三个问题先答出来，再看内部实现，效率会高很多。

## 下一章做什么

最后一章我会给你一个“从教程走回 AgentCore 项目”的练习路径，这样你可以边学边对照，不会卡在抽象层切换上。
