# 简单Git操作指南

## 1. Git是什么？
Git是一个工具，用来：
- 保存代码的历史版本
- 方便多人协作开发
- 可以回到之前的代码版本

## 2. Git基本工作流程图

```
工作区 (修改文件) → 暂存区 (准备提交) → 仓库 (永久保存)
```

## 3. 常用Git命令

### 初始化仓库
```bash
# 在项目文件夹中执行
git init
```

### 配置身份信息
```bash
# 只需要执行一次
git config --global user.name "你的名字"
git config --global user.email "你的邮箱"
```

### 查看文件状态
```bash
# 查看哪些文件被修改了
git status
```

### 添加文件到暂存区
```bash
# 添加单个文件
git add 文件名

# 添加所有文件
git add .
```

### 提交代码
```bash
# 提交暂存区的文件，并写上说明
git commit -m "这次修改做了什么"
```

### 查看提交历史
```bash
# 查看提交记录
git log

# 简化版查看
git log --oneline
```

### 回退到之前的提交

#### 方法一：安全回退（推荐）
```bash
# 创建一个新提交来撤销之前的修改
git revert 提交ID
```

#### 方法二：直接回退（慎用）
```bash
# 硬回退，会丢失之后的所有修改
git reset --hard 提交ID
```

## 4. 实际操作示例

### 场景1：第一次使用Git
```bash
# 1. 创建项目文件夹
mkdir my_project
cd my_project

# 2. 初始化Git仓库
git init

# 3. 配置身份信息
git config --global user.name "张三"
git config --global user.email "zhangsan@example.com"

# 4. 创建一个文件
echo "这是我的第一个文件" > readme.txt

# 5. 查看状态
git status

# 6. 添加文件到暂存区
git add readme.txt

# 7. 提交代码
git commit -m "添加readme文件"
```

### 场景2：修改文件并提交
```bash
# 1. 修改文件内容
echo "这是修改后的内容" >> readme.txt

# 2. 查看状态
git status

# 3. 添加修改到暂存区
git add readme.txt

# 4. 提交修改
git commit -m "更新readme文件"
```

### 场景3：查看提交历史
```bash
# 查看提交历史
git log --oneline
```
输出示例：
```
a1b2c3d 更新readme文件
e4f5g6h 添加readme文件
```

### 场景4：回退到之前的提交
```bash
# 假设要回到"添加readme文件"这个版本
# 提交ID是 e4f5g6h

# 使用revert安全回退
git revert a1b2c3d
```

## 5. 常见问题解答

### Q: 如何查看当前有哪些文件被修改了？
A: 使用 `git status` 命令

### Q: 提交信息怎么写比较好？
A: 简单明了地描述这次修改，比如：
- "添加登录功能"
- "修复用户注册bug"
- "更新README文档"

### Q: 不小心提交了错误的文件怎么办？
A: 如果还没有推送到远程仓库，可以使用：
```bash
# 修改最后一次提交
git commit --amend
```

### Q: 如何撤销工作区的修改？
A: 使用以下命令：
```bash
# 撤销单个文件的修改
git checkout -- 文件名

# 撤销所有文件的修改
git checkout -- .
```

### Q: 如何撤销已经添加到暂存区的文件？
A: 使用以下命令：
```bash
# 将文件从暂存区移回工作区
git reset HEAD 文件名
```

## 6. 重要提醒

1. **提交前先查看状态**：使用 `git status` 确认要提交的文件
2. **写清楚提交信息**：帮助自己和他人理解每次修改的内容
3. **回退操作要谨慎**：特别是 `git reset --hard` 会丢失代码
4. **团队协作时避免修改历史**：使用 `git revert` 更安全

## 7. 总结

Git的核心操作就是：
1. 修改文件（在工作区）
2. `git add` （添加到暂存区）
3. `git commit` （提交到仓库）

掌握这三个步骤，就能有效地管理代码版本了！