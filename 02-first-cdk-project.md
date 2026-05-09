# 0200 创建第一个 CDK 项目

这一章的目标很简单：跑通一个最小可工作的 CDK 项目。

## 先理解你要创建什么

我们先做一个最基础的例子：

- 一个 CDK TypeScript 项目
- 里面只有一个 `Stack`
- 这个 `Stack` 创建一个 S3 Bucket

为什么选 S3 Bucket：

- 它足够简单
- 配置项不算太多
- 后面讲 L1/L2/L3 时也方便拿它做对比

## 环境准备

建议先有这些基础环境：

```bash
node -v
npm -v
aws --version
```

安装 CDK CLI：

```bash
npm install -g aws-cdk
```

第一次在账号/区域使用 CDK，通常还需要 bootstrap：

```bash
cdk bootstrap aws://<account-id>/<region>
```

例子：

```bash
cdk bootstrap aws://123456789012/ap-southeast-1
```

## 初始化项目

创建一个 TypeScript CDK 项目：

```bash
mkdir my-cdk-demo
cd my-cdk-demo
cdk init app --language typescript
```

初始化后你通常会看到这些文件：

- `bin/`：CDK 程序入口
- `lib/`：放 `Stack` 或自定义 constructs
- `test/`：测试
- `cdk.json`：CDK 配置
- `package.json`：Node 依赖和脚本

## 典型目录结构

常见结构大概像这样：

```text
my-cdk-demo/
  bin/
    my-cdk-demo.ts
  lib/
    my-cdk-demo-stack.ts
  test/
  cdk.json
  package.json
  tsconfig.json
```

## 入口文件在做什么

`bin/my-cdk-demo.ts` 一般会长这样：

```ts
#!/usr/bin/env node
import * as cdk from 'aws-cdk-lib';
import { MyCdkDemoStack } from '../lib/my-cdk-demo-stack';

const app = new cdk.App();

new MyCdkDemoStack(app, 'MyCdkDemoStack', {
  env: {
    account: process.env.CDK_DEFAULT_ACCOUNT,
    region: process.env.CDK_DEFAULT_REGION,
  },
});
```

这段代码的含义是：

- 创建一个 `App`
- 在这个 `App` 里创建一个 `Stack`
- 告诉这个 `Stack` 应该部署到哪个账号和区域

## Stack 文件在做什么

然后你在 `lib/my-cdk-demo-stack.ts` 里写资源：

```ts
import * as cdk from 'aws-cdk-lib';
import * as s3 from 'aws-cdk-lib/aws-s3';
import { Construct } from 'constructs';

export class MyCdkDemoStack extends cdk.Stack {
  constructor(scope: Construct, id: string, props?: cdk.StackProps) {
    super(scope, id, props);

    new s3.Bucket(this, 'DemoBucket', {
      versioned: true,
      encryption: s3.BucketEncryption.S3_MANAGED,
      blockPublicAccess: s3.BlockPublicAccess.BLOCK_ALL,
    });
  }
}
```

这就是一个很标准的 L2 用法。

## 你真正该掌握的工作流

### 1. 编译

```bash
npm run build
```

### 2. 合成 CloudFormation 模板

```bash
npx cdk synth
```

你会看到终端输出一大段 CloudFormation YAML。

重点不是把 YAML 全看懂，而是意识到：

- 你写的是 TypeScript
- CDK 最终把它转成了 CloudFormation

### 3. 看差异

```bash
npx cdk diff
```

这个命令非常重要。它会告诉你当前代码和已部署资源之间的变化。

工程里真正改资源时，很多人会先看 `diff`，再决定是否部署。

### 4. 部署

```bash
npx cdk deploy
```

部署成功后，AWS 里会出现一个 CloudFormation Stack，里面包含你的 S3 Bucket。

## 这时候你已经学会了什么

如果你能独立说清下面几句话，就说明入门成功了：

1. `bin/` 是入口，负责创建 `App` 和 `Stack`。
2. `lib/` 里定义 `Stack`，资源通常写在这里。
3. `cdk synth` 是把代码变成模板。
4. `cdk diff` 是看变更。
5. `cdk deploy` 是真正发到 AWS。

## 暂时先不要纠结的点

现在先不要深究这些问题：

- 为什么有时要写 `env`
- 为什么有些属性是可选的
- 为什么资源名字和逻辑 ID 不完全一样

这些后面都会自然碰到。现在先把主流程记住。

## 下一章做什么

下一章我们不再只停留在“能跑”，而是专门用一个例子把 `L1 / L2 / L3 constructs` 全走一遍。那一章会是你后面读 AgentCore 项目的关键基础。
