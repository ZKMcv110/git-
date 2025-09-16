# 代码恢复和预防措施指南

## 1. 代码恢复方法

### 1.1 检查编辑器历史记录
大多数现代代码编辑器都有历史记录功能：

#### VS Code
1. 右键点击被修改的文件
2. 选择"Open Timeline"（打开时间线）
3. 查看文件的历史版本

#### 其他编辑器
- Sublime Text: File → Open Recent
- Atom: File → Reopen Last Item
- Vim: :earlier 1h (回到1小时前的版本)

### 1.2 检查操作系统文件历史记录

#### Windows 文件历史记录
1. 右键点击文件所在的文件夹
2. 选择"属性"
3. 点击"以前的版本"选项卡
4. 选择一个版本并点击"还原"

#### Mac 时间机器
1. 在Finder中打开文件位置
2. 从菜单栏选择"时间机器"
3. 浏览并选择之前的版本

### 1.3 检查临时文件和备份
1. 检查文件夹中是否有以下文件：
   - 文件名~ (波浪号后缀)
   - .bak 后缀文件
   - .tmp 临时文件
2. 检查回收站是否有误删的文件

### 1.4 从其他来源恢复
1. 检查是否有云端备份（OneDrive、Google Drive、Dropbox等）
2. 检查邮件中是否有之前发送的代码附件
3. 向同事或朋友询问是否有代码副本

## 2. 预防措施

### 2.1 立即开始使用Git
即使项目已经进行了一段时间，也应该立即开始使用Git：

```bash
# 1. 在项目文件夹中打开命令行
# 2. 初始化Git仓库
git init

# 3. 添加所有文件
git add .

# 4. 创建第一个提交
git commit -m "初始提交"
```

### 2.2 定期备份代码
1. 使用云存储服务（OneDrive、Google Drive、Dropbox等）
2. 定期将代码复制到其他位置
3. 使用外部硬盘进行备份

### 2.3 使用专业的代码托管平台
1. GitHub (https://github.com)
2. GitLab (https://gitlab.com)
3. Gitee (https://gitee.com) - 国内用户推荐

这些平台提供：
- 免费的代码存储
- 完整的版本历史记录
- 多人协作功能
- 云端备份

## 3. 为什么需要使用Git？

### 3.1 保护代码安全
- 防止意外修改或删除
- 可以随时回到之前的版本
- 提供完整的修改历史记录

### 3.2 提高开发效率
- 方便团队协作
- 可以并行开发不同功能
- 合并代码时能自动处理大部分冲突

### 3.3 职业发展
- Git是程序员必备技能
- 大多数公司都使用Git进行版本控制
- 有助于展示个人项目和技能

## 4. 立即行动建议

### 4.1 今天就开始使用Git
1. 安装Git（如果尚未安装）
2. 配置用户信息：
   ```bash
   git config --global user.name "你的名字"
   git config --global user.email "你的邮箱"
   ```
3. 在项目文件夹中初始化Git仓库：
   ```bash
   git init
   git add .
   git commit -m "初始提交"
   ```

### 4.2 创建第一个远程备份
1. 在GitHub或Gitee上创建账户
2. 创建一个新的代码仓库
3. 将本地代码推送到远程仓库：
   ```bash
   git remote add origin 你的远程仓库地址
   git push -u origin master
   ```如果遇到http网络问题用下面的ssh推送
git remote set-url origin git@github.com:ZKMcv110/porcelain-restoration-game.git
git push origin ZKMcv110-patch-1

## 5. 总结

虽然这次代码被改坏了很遗憾，但这是一个很好的学习机会。通过这次经历，希望您能认识到使用版本控制系统的重要性。

从现在开始使用Git，可以避免将来再次遇到类似的问题。Git不仅能够保护您的代码安全，还能提高开发效率，是每个程序员都应该掌握的重要工具。

如果您需要进一步的帮助来安装Git或学习如何使用Git，请参考我们之前创建的simple_git_guide.md文件。
