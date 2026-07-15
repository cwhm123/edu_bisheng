# Git 协作简明说明

本文分两部分：

- 组员：怎么 clone、建分支、提交 PR
- 仓库负责人：怎么接收大家的提交并合并到 `main`

## 一、组员操作说明

### 1. 首次下载仓库

先确保你已经有 GitHub 账号，并且仓库负责人已经邀请你加入私有仓库。

克隆仓库：

```bash
git clone git@github.com:Fsly/bisheng-2.4.0-beta1-immc.git
cd bisheng-2.4.0-beta1-immc
```

如果你本机没有配置 SSH，也可以使用 HTTPS 地址，但长期建议配置 SSH。

### 2. 每次开始开发前

先切到主分支，并拉取最新代码：

```bash
git checkout main
git pull origin main
```

### 3. 创建自己的分支

不要直接在 `main` 上改代码。每次开发都新建分支：

```bash
git checkout -b feature/你的功能名
```

示例：

```bash
git checkout -b feature/login-fix
git checkout -b feature/chat-export
git checkout -b fix/docker-config
```

### 4. 本地提交代码

开发完成后：

```bash
git add .
git commit -m "feat: 这里写本次改动"
```

示例：

```bash
git commit -m "feat: add chat export"
git commit -m "fix: correct docker config"
```

### 5. 把分支上传到 GitHub

```bash
git push -u origin feature/你的功能名
```

第一次 push 后，后续继续提交同一分支时，直接 `git push` 即可。

### 6. 提交 PR

代码推送到 GitHub 后：

1. 打开仓库页面
2. GitHub 通常会提示你刚推送了一个新分支
3. 点击 `Compare & pull request`
4. `base` 选 `main`
5. `compare` 选你自己的分支
6. 填写标题和说明
7. 点击 `Create pull request`

### 7. 日常约定

- 不要直接修改并 push `main`
- 每个需求或修复都用单独分支
- 提交前先 `git pull origin main`
- PR 标题尽量写清楚改了什么

## 二、仓库负责人操作说明

### 1. 接收组员提交

组员 push 自己的分支并发起 PR 后，你会在 GitHub 仓库页面看到 Pull Request。

入口通常是：

- 仓库顶部的 `Pull requests`
- 或首页的 PR 提示

### 2. 查看改动

点开某个 PR 后，重点看：

- 改了哪些文件
- 改动是否符合本次需求
- 有没有误改不相关内容
- 是否会影响部署或已有功能

如果发现问题，可以直接在 PR 里评论，让组员继续修改并 push 到同一分支。PR 会自动更新。

### 3. 合并到主分支

确认没问题后：

1. 打开该 PR
2. 点击 `Merge pull request`
3. 再点击 `Confirm merge`

合并完成后，组员的改动就进入 `main` 了。

### 4. 合并后更新本地

你自己的本地仓库执行：

```bash
git checkout main
git pull origin main
```

这样本地 `main` 就和 GitHub 上最新版本一致。

### 5. 需要发布或部署时

建议只从 `main` 进行部署，不要从个人分支部署。

推荐流程：

1. 组员提交 PR
2. 负责人审核并合并到 `main`
3. 从 `main` 打包或部署到服务器

### 6. 如果组员改错了

如果某次合并后发现问题，不要直接删除仓库内容。常见做法有两种：

- 让组员继续修复，再提一个新的 PR
- 负责人用 Git 回退某次提交

如果后面你需要，我可以再补一份“出问题时怎么回退版本”的说明。

## 三、最短协作流程

组员：

```bash
git checkout main
git pull origin main
git checkout -b feature/xxx
git add .
git commit -m "feat: xxx"
git push -u origin feature/xxx
```

然后去 GitHub 提 PR。

负责人：

```bash
git checkout main
git pull origin main
```

然后到 GitHub 查看 PR，确认后合并到 `main`。
