# Git 使用说明书

## 目录
1. [Git 基本概念](#git-基本概念)
2. [初始化仓库](#初始化仓库)
3. [添加文件到暂存区](#添加文件到暂存区)
4. [提交代码](#提交代码)
5. [查看提交历史](#查看提交历史)
6. [回退到之前的提交](#回退到之前的提交)
7. [实用技巧和最佳实践](#实用技巧和最佳实践)

---

## Git 基本概念

### 什么是 Git？
Git 是一个分布式版本控制系统，用于跟踪文件变化和协调多人协作开发。

### Git 的三个工作区域
1. **工作区 (Working Directory)**: 你当前正在处理的文件
2. **暂存区 (Staging Area)**: 临时保存即将提交的文件快照
3. **Git 目录 (Git Directory)**: 存储项目元数据和对象数据库

### Git 的基本工作流程
1. 在工作区修改文件
2. 将修改的文件添加到暂存区
3. 提交更新，将暂存区的文件快照永久保存到 Git 目录

---

## 初始化仓库

### 创建新的 Git 仓库
```bash
# 在当前目录初始化 Git 仓库
git init

# 克隆远程仓库
git clone <repository_url>
```

### 配置用户信息
```bash
# 设置全局用户名和邮箱
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# 设置当前仓库的用户名和邮箱（覆盖全局设置）
git config user.name "Your Name"
git config user.email "your.email@example.com"
```

---

## 添加文件到暂存区

### 基本命令
```bash
# 添加单个文件到暂存区
git add <file_name>

# 添加所有修改的文件到暂存区
git add .

# 添加特定类型的文件
git add *.txt

# 添加整个目录
git add <directory_name>
```

### 查看状态
```bash
# 查看工作区和暂存区的状态
git status

# 简化版状态查看
git status -s
```

---

## 提交代码

### 基本提交命令
```bash
# 提交暂存区的文件，并添加提交信息
git commit -m "提交信息"

# 跳过暂存区，直接提交所有已跟踪文件的修改
git commit -a -m "提交信息"

# 修改上次提交（修改提交信息或添加遗漏的文件）
git commit --amend
```

### 提交信息规范
- 使用清晰、简洁的语言描述修改内容
- 以动词开头，如"添加"、"修复"、"更新"等
- 第一行是简短摘要（50个字符以内）
- 如果需要详细说明，空一行后继续写

---

## 查看提交历史

### 基本查看命令
```bash
# 查看提交历史
git log

# 简化版提交历史（一行显示）
git log --oneline

# 查看最近几次提交
git log -n <number>

# 图形化显示分支历史
git log --graph

# 查看所有分支的提交历史
git log --all
```

### 比较差异
```bash
# 查看工作区与最后一次提交的差异
git diff

# 查看暂存区与最后一次提交的差异
git diff --cached

# 比较两个提交之间的差异
git diff <commit1> <commit2>
```

---

## 回退到之前的提交

### 查看提交历史并获取提交哈希
```bash
# 查看提交历史及哈希值
git log --oneline
```

### 回退方法

#### 1. 使用 git reset（修改历史）
```bash
# 软回退：保留工作区和暂存区的修改
git reset --soft <commit_hash>

# 混合回退：保留工作区修改，清空暂存区
git reset --mixed <commit_hash>
# 或简写为
git reset <commit_hash>

# 硬回退：丢弃所有修改，完全回到指定提交
git reset --hard <commit_hash>
```

#### 2. 使用 git revert（创建新提交来撤销）
```bash
# 创建一个新提交来撤销指定提交的修改
git revert <commit_hash>

# 撤销多个提交
git revert <oldest_commit_hash>..<latest_commit_hash>
```

### 选择合适的回退方法
- **git reset**: 适用于本地修改，未推送到远程仓库
- **git revert**: 适用于已推送到远程仓库的提交，更安全

---

## 实用技巧和最佳实践

### 分支管理
```bash
# 查看所有分支
git branch

# 创建新分支
git branch <branch_name>

# 切换分支
git checkout <branch_name>

# 创建并切换到新分支
git checkout -b <branch_name>

# 合并分支
git merge <branch_name>

# 删除分支
git branch -d <branch_name>
```

### 远程仓库操作
```bash
# 查看远程仓库
git remote -v

# 推送到远程仓库
git push origin <branch_name>

# 从远程仓库拉取
git pull origin <branch_name>

# 获取远程仓库更新（不自动合并）
git fetch origin
```

### 其他实用命令
```bash
# 查看命令历史
git reflog

# 临时保存当前工作
git stash

# 恢复临时保存的工作
git stash pop

# 创建标签
git tag <tag_name>

# 推送标签到远程仓库
git push origin --tags
```

---

## 常见问题和解决方案

### 1. 如何撤销工作区的修改？
```bash
# 撤销单个文件的修改
git checkout -- <file_name>

# 撤销所有文件的修改
git checkout -- .
```

### 2. 如何撤销暂存区的文件？
```bash
# 将文件从暂存区移回工作区
git reset HEAD <file_name>
```

### 3. 如何修改最后一次提交？
```bash
# 修改提交信息
git commit --amend -m "新的提交信息"

# 添加遗漏的文件到上次提交
git add <forgotten_file>
git commit --amend --no-edit
```

### 4. 如何处理提交冲突？
```bash
# 拉取远程更新时发生冲突
git pull origin <branch_name>

# 手动解决冲突后
git add <resolved_files>
git commit -m "解决合并冲突"
```

---

## 总结

Git 是一个强大的版本控制系统，掌握其基本操作对于代码管理至关重要。通过不断实践这些命令，您将能够更高效地管理代码版本和协作开发。