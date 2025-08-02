# 🚀 部署指南 - GitHub + Vercel

## 📋 准备工作

### 1. 确保文件完整
```
图文站/
├── index.html      ✅ 主页面
├── styles.css      ✅ 样式文件
├── script.js       ✅ 功能脚本
├── README.md       ✅ 项目文档
└── deploy.md       ✅ 部署指南（本文件）
```

### 2. 检查文件内容
- 确保所有文件都已保存
- 确保没有语法错误
- 确保所有功能正常工作

## 🌟 部署步骤

### 第一步：创建 GitHub 仓库

1. **访问 GitHub**
   - 打开 [github.com](https://github.com)
   - 登录你的账号

2. **创建新仓库**
   - 点击右上角 "+" → "New repository"
   - Repository name: `image-compressor`
   - Description: `专业的图片压缩工具，支持批量处理、多种格式转换`
   - 选择 "Public"
   - 不要勾选 "Add a README file"
   - 点击 "Create repository"

### 第二步：上传代码

#### 方法 A：使用 GitHub Desktop（推荐）

1. **下载安装**
   - 访问 [desktop.github.com](https://desktop.github.com)
   - 下载并安装 GitHub Desktop

2. **克隆仓库**
   - 打开 GitHub Desktop
   - File → Clone repository
   - 选择你的仓库
   - 选择本地路径

3. **复制文件**
   - 将所有项目文件复制到克隆的文件夹
   - 回到 GitHub Desktop

4. **提交推送**
   - 填写提交信息：`Initial commit: 图片压缩工具`
   - 点击 "Commit to main"
   - 点击 "Push origin"

#### 方法 B：使用网页上传

1. **上传文件**
   - 在 GitHub 仓库页面
   - 点击 "uploading an existing file"
   - 拖拽所有项目文件
   - 填写提交信息
   - 点击 "Commit changes"

### 第三步：Vercel 部署

1. **注册 Vercel**
   - 访问 [vercel.com](https://vercel.com)
   - 点击 "Sign Up"
   - 选择 "Continue with GitHub"

2. **导入项目**
   - 点击 "New Project"
   - 找到你的仓库
   - 点击 "Import"

3. **配置部署**
   - Project Name: `image-compressor`
   - Framework Preset: `Other`
   - 其他选项保持默认

4. **开始部署**
   - 点击 "Deploy"
   - 等待部署完成

## 🎉 部署完成

### 获取访问链接
- **生产链接**: `https://你的项目名.vercel.app`
- **自动更新**: 每次推送代码到 GitHub 都会自动重新部署

### 分享给朋友
- 将链接发送给朋友
- 他们可以直接在浏览器中使用
- 无需安装任何软件

## 🔧 后续维护

### 更新网站
1. 修改本地文件
2. 推送到 GitHub
3. Vercel 自动重新部署

### 自定义域名（可选）
1. 在 Vercel 项目设置中
2. 添加自定义域名
3. 配置 DNS 解析

## 🐛 常见问题

### Q: 部署失败怎么办？
A: 检查文件是否有语法错误，确保所有文件都已上传

### Q: 网站打开空白？
A: 检查浏览器控制台错误，确保文件路径正确

### Q: 功能不工作？
A: 确保使用现代浏览器，检查 JavaScript 是否正常加载

### Q: 如何更新网站？
A: 修改本地文件 → 推送到 GitHub → Vercel 自动重新部署

## 📞 技术支持

如果遇到问题：
1. 检查 GitHub 仓库是否正确
2. 查看 Vercel 部署日志
3. 确认所有文件都已上传
4. 测试本地文件是否正常

---

**部署完成后，你的朋友就可以通过链接访问你的图片压缩工具了！** 🎊 