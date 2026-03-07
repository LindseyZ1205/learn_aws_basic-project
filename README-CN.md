# 为 AWS IAM User 创建 Credential：给你的"云员工"发工牌

## 📋 本节目标

学完这节，你将能够：

- 理解什么是 AWS Credential（Access Key + Secret Key）
- 在 AWS 控制台为 IAM User 创建 Access Key
- 将 Credential 安全地保存到 LastPass 密码管理器中

## 🎯 为什么要学这个？

想象你刚入职一家公司，HR 给你办了员工身份（工号、姓名都录入系统了），但还没发工牌。没有工牌，你进不了办公室、刷不了门禁、也用不了公司的任何设施。

AWS 的世界也是一样的。之前你已经创建了一个 IAM User（相当于在公司系统里注册了一个"云员工"），但这个"员工"目前还没有工牌——也就是没有 **Credential（凭证）**。

没有 Credential，这个 IAM User 就像一个"有名字但进不了门的人"：系统知道它存在，但它无法证明自己的身份，自然也就无法执行任何操作。

今天我们要做的，就是给这个 IAM User 发一张"工牌"——创建一组 **Access Key**，然后把它安全地保管好。

---

## 📝 前置知识提示

本教程假设你已经了解以下内容：

- 拥有一个 AWS 账号并能登录 AWS Console
- 已经创建了一个 IAM User（如果还没有，需要先完成 IAM User 的创建）
- 已经安装并配置好 LastPass（或其他密码管理工具）

---

## 📖 核心概念：Access Key 是什么？

AWS 的 Credential 由两部分组成，它们永远是**成对出现**的：

**Access Key ID** — 相当于你的"工号"，用来告诉 AWS "我是谁"。它长这个样子：`` AKIAIOSFODNN7EXAMPLE ``

**Secret Access Key** — 相当于你的"密码"或"指纹"，用来证明"我确实是这个人"。它长这个样子：`` wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY ``

类比一下：Access Key ID 就像你的银行卡号（可以告诉别人），Secret Access Key 就像你的银行卡密码（绝对不能告诉别人）。两者结合在一起，才能完成身份验证。

**关于用途：** 这组 Credential 未来会在很多场景中用到——比如在本地电脑上配置 AWS CLI、让你的代码调用 AWS 服务、或者在部署工具中连接 AWS。现在你不需要知道具体怎么用，只需要知道"这是一个很重要的东西，以后会用到"，然后把它保管好就行。

---

## 💻 实战：创建 Access Key

整个过程大约 5 分钟。

### 第一步：进入 IAM User 详情页

登录 AWS Console 后，在顶部搜索框输入 "IAM"，点击进入 **IAM** 服务。

在左侧导航菜单的 **Access Management** 分类下，找到 **Users** 选项并点击。你会看到你之前创建的 IAM User 列表。

点击你要创建 Credential 的用户名（比如 `` bedrock-api-user ``），进入该用户的详情页面。

![01-create-credentials.png](./img/03-Create-AWS-Credentials/03-Create-AWS-Credentials-1.png)

### 第二步：找到 Security credentials 标签页

进入用户详情页后，你会看到页面上方有一排标签页：**Permissions**、**Groups**、**Tags**、**Security credentials**、**Last Accessed**。

点击 **Security credentials**（安全凭证）标签页。

页面会向下展开，你会看到几个区域：Console sign-in、Multi-factor authentication (MFA)，以及我们要找的 **Access keys** 区域。

在 **Access keys** 区域的右侧，有一个带边框的 **Create access key** 按钮，点击它。

![01-create-credentials.png](./img/03-Create-AWS-Credentials/03-Create-AWS-Credentials-2.png)

### 第三步：选择 Use case（使用场景）

点击 Create access key 后，你会进入一个新页面，AWS 会问你打算怎么用这个 Key。页面上列出了几个选项：

- **Command Line Interface (CLI)** — 在终端/命令行中使用
- **Local code** — 在本地开发环境的代码中使用
- **Application running on an AWS compute service** — 在 AWS 云服务上运行的应用
- **Third-party service** — 第三方服务
- **Application running outside AWS** — 在 AWS 之外运行的应用
- **Other** — 其他用途

选择 **Command Line Interface (CLI)**。这是最常见的选择，因为我们未来最先用到这组 Key 的场景就是在终端里配置 AWS CLI。

选择后，页面下方会出现一个黄色的 **Alternatives recommended** 提示框，建议你考虑其他认证方式。这个提示是 AWS 的安全建议，了解即可，不影响我们的操作。

在提示框下方，勾选 **"I understand the above recommendation and want to proceed to create an access key."** 确认框。

然后点击右下角的 **Next** 按钮。

![02-create-credentials.png](./img/03-Create-AWS-Credentials/03-Create-AWS-Credentials-3.png)

### 第四步：设置 Description tag（可选）

下一个页面会让你为这个 Key 添加一个描述标签（Description tag）。这个步骤是可选的，但强烈建议填写。

在 **Description tag value** 输入框中，写一段简短的说明，比如：

`` For learning AWS services and personal portfolio project ``

这个描述帮助你日后辨认这个 Key 是做什么用的——当你有多个 Key 的时候，这个描述就变得非常重要了。

填好后，点击 **Create access key** 按钮。

### 第五步：保存你的 Credential！（最关键的一步）

⚠️ **这是整个流程中最重要的一步！**

创建成功后，页面会显示你的 Access Key ID 和 Secret Access Key。

**请注意这个关键警告：Secret Access Key 只会在这个页面显示一次！** 一旦你离开这个页面，就再也看不到 Secret Access Key 了。如果你没有保存就关闭了页面，这个 Key 就"废了"——你只能删掉它，重新创建一个。

现在，你有两件事要做：

**第一：点击 Download .csv file 按钮**，把包含两个 Key 的 CSV 文件下载到电脑。这是一个临时备份，确保你不会因为手滑复制错了而丢失 Key。

**第二：立刻把 Credential 保存到 LastPass。** 具体做法：

1. 打开 LastPass Vault
2. 点击右下角的红色 **+** 按钮，选择 **Password** 类型
3. 填写以下信息：

| 字段 | 填写内容 |
| --- | --- |
| **Name** | `` AWS IAM - bedrock-api-user Access Key ``（或你的用户名） |
| **URL** | `` https://console.aws.amazon.com `` |
| **Username** | 粘贴你的 **Access Key ID** |
| **Password** | 粘贴你的 **Secret Access Key** |
| **Notes** | 填写备注信息（见下方示例） |
**Notes 示例：**

```
AWS Account: [你的 AWS 账号 ID]
IAM User: bedrock-api-user
创建时间: 2025-01
用途: 学习 AWS 服务 / 个人项目
描述: For learning AWS services and personal portfolio project

重要提示:
- Secret Key 只显示一次，此处是唯一备份
- 不要分享给任何人
- 不要提交到 GitHub
- 建议每 3-6 个月轮换

```

4. 点击保存

**保存完成后**，你可以删除刚才下载的 CSV 文件——因为 LastPass 里已经有完整的备份了。留着 CSV 文件反而是安全隐患（万一电脑被别人用了，文件就暴露了）。

最后，点击 **Done** 完成整个流程。

---

## ⚠️ 安全注意事项

这组 Credential 就像你银行账户的密码。它能让持有者以你的名义操作 AWS 资源（而这些操作是要花钱的！）。所以：

❌ **绝对不要**把 Key 写在代码里然后提交到 GitHub — 这是最常见的安全事故，互联网上有专门的机器人扫描 GitHub 上泄露的 AWS Key

❌ **绝对不要**通过微信、邮件、Slack 等任何聊天工具发送 Key

❌ **绝对不要**把 Key 写在便签纸上贴在屏幕旁边

✅ **只在** LastPass（或其他密码管理器）里保存

✅ **定期轮换**（每 3-6 个月创建新的 Key，删除旧的）

✅ **不用的 Key 及时删除**（在 IAM 控制台的 Security credentials 页面操作）

---

## 👨‍🏫 导师寄语：Credential 管理是你的"安全肌肉记忆"

今天做的事情看起来很简单——创建一个 Key，存到 LastPass，完事了。但我想和你聊聊为什么这个"小事"其实非常重要。

### 安全事故，往往起于小事

在真实的工作中，最常见的安全事故不是什么高深的黑客攻击，而是最基础的凭证泄露。

每年都有大量的案例：开发者不小心把 AWS Key 提交到 GitHub 的 public repository，几分钟之内就被自动化机器人发现，然后账号被盗用来挖矿。一觉醒来，收到几千甚至几万美元的 AWS 账单。

这种事故的根因，往往就是在学习阶段没有养成好的 Credential 管理习惯。当时觉得"这只是个测试账号，无所谓"，但坏习惯一旦形成，到了工作中也会不自觉地犯同样的错误。

### "小心翼翼"不是胆小，是专业

在安全领域，有一句话广为流传：**安全不是产品，而是习惯。**

你今天养成的习惯——创建 Key 后第一时间存入密码管理器、不随意分享、定期检查——这些看似微不足道的动作，会在未来保护你免于很多不必要的麻烦。

想象一下面试时，面试官问你："你们团队是怎么管理 cloud credentials 的？"你能自信地回答出一套完整的安全实践，这本身就是一种专业素养的体现。

### 一个底层原则：把"谨慎"变成"本能"

安全管理的最高境界，不是每次都提醒自己"要小心"，而是让安全操作变成不需要思考的本能——就像你出门会自然检查有没有带钥匙一样。

从今天开始，每次遇到任何 Credential（不只是 AWS，还有 API Key、SSH Key、数据库密码），都按同样的流程处理：创建 → 立即保存到密码管理器 → 记录用途 → 不留临时副本。

做多了，这就成了你的"安全肌肉记忆"。

---

## ✅ 完成检查清单

- [ ] **找到了 IAM User 的 Security credentials 标签页** — 知道从哪里进入创建 Access Key 的页面
- [ ] **成功创建了 Access Key** — 选择了 CLI 使用场景，确认并完成创建
- [ ] **在 LastPass 中保存了完整的 Credential** — Access Key ID 存在 Username 字段，Secret Access Key 存在 Password 字段，Notes 中记录了用途和注意事项
- [ ] **删除了临时下载的 CSV 文件** — 不在电脑上留下明文的 Key 文件
- [ ] **理解了安全注意事项** — 知道 Key 不能出现在代码、聊天记录、或任何不安全的地方

## 💡 关键要点总结

- **Access Key = Access Key ID + Secret Access Key**，两者成对出现，缺一不可
- **Secret Access Key 只显示一次**，创建后必须立即保存
- **LastPass 是保存 Credential 的最佳位置**，不要用便签、记事本、或代码注释
- **安全是习惯，不是产品**——从现在开始养成好的 Credential 管理习惯
- **这组 Key 以后会用到**，现在只需要保管好，具体用法后续学习