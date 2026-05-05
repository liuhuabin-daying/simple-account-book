# 极简记账 - 本地记账工具

> 一个简单、快速、完全本地化的个人记账网页应用

## 项目简介

极简记账是一个面向普通个人用户的轻量级记账工具，采用纯前端开发，无需后端服务器，所有数据存储在浏览器本地，安全可靠。

### 核心特点

- 🚀 零后端、零部署、零依赖
- 💾 本地数据存储，刷新不丢失
- 📱 完全响应式，支持电脑/手机/平板
- 🎨 极简 UI 设计，新手友好
- 🔄 实时统计，收支一目了然

## 功能介绍

### 1. 快速记账
- 支持支出/收入类型切换
- 预设分类：餐饮、交通、购物、住宿、娱乐、工资、红包、其他
- 支持金额、备注、日期记录
- 表单自动校验

### 2. 数据统计
- 今日支出/收入实时统计
- 本月支出/收入实时统计
- 自动计算本月结余
- 红色支出、绿色收入，视觉清晰

### 3. 账单管理
- 按时间倒序展示所有账单
- 每条账单显示日期、分类、备注、金额
- 支持单条删除
- 支持一键清空所有账单

### 4. 数据持久化
- 基于 LocalStorage 本地存储
- 页面刷新、关闭浏览器数据不丢失
- 换设备需手动导出数据

## 本地运行方法

### 方法一：直接打开（推荐）

1. 双击 `index.html` 文件
2. 浏览器自动打开即可使用

### 方法二：使用本地服务器

```bash
# 使用 Python 启动
python -m http.server 8000

# 或使用 Node.js http-server
npx http-server
```

然后在浏览器访问 `http://localhost:8000`

## 技术栈

- **HTML5** - 页面结构
- **Tailwind CSS v3** - UI 样式框架
- **原生 JavaScript** - 业务逻辑
- **Font Awesome** - 图标库
- **LocalStorage API** - 数据存储

## 数据存储说明

本应用使用浏览器的 LocalStorage API 进行数据存储：

- 数据存储位置：浏览器本地存储
- 存储键名：`accountBookData`
- 数据格式：JSON 字符串
- 持久性：永久保存（除非手动清空浏览器数据）

### 注意事项

- 数据仅保存在当前浏览器中，换浏览器或设备不会同步
- 清空浏览器缓存/LocalStorage 会导致数据丢失
- 建议定期手动备份重要数据

## 部署到 GitHub Pages

### 前置准备

1. 注册 GitHub 账号：https://github.com
2. 安装 Git：https://git-scm.com/downloads

### 部署步骤

#### 1. 初始化 Git 仓库

```bash
# 进入项目目录
cd /Users/liuhuabin/simple-account-book

# 初始化 Git 仓库
git init

# 添加所有文件
git add .

# 创建首次提交
git commit -m "Initial commit: 极简记账工具"
```

#### 2. 创建 GitHub 仓库

1. 登录 GitHub，点击右上角 `+` → `New repository`
2. 仓库名填写：`simple-account-book`
3. 设置为 Public（公开）
4. **不要**勾选 "Initialize this repository with a README"
5. 点击 `Create repository`

#### 3. 推送代码到 GitHub

```bash
# 添加远程仓库（替换 YOUR_USERNAME 为你的 GitHub 用户名）
git remote add origin https://github.com/YOUR_USERNAME/simple-account-book.git

# 推送到 main 分支
git branch -M main
git push -u origin main
```

#### 4. 启用 GitHub Pages

1. 在 GitHub 仓库页面，点击 `Settings` 标签
2. 在左侧菜单找到 `Pages`（在 "Code and automation" 下）
3. 在 `Build and deployment` 下：
   - `Source` 选择 `Deploy from a branch`
   - `Branch` 选择 `main`，目录选择 `/ (root)`
   - 点击 `Save`

4. 等待 1-2 分钟，刷新页面，会看到：
   ```
   Your site is live at https://YOUR_USERNAME.github.io/simple-account-book/
   ```

点击链接即可访问部署好的网站！

### 部署到其他平台

#### Vercel（推荐，更快）

1. 访问 https://vercel.com，注册/登录
2. 点击 `Add New` → `Project`
3. 导入 GitHub 仓库
4. 点击 `Deploy`，等待完成

#### Netlify

1. 访问 https://netlify.com，注册/登录
2. 直接拖拽 `index.html` 文件到页面
3. 自动完成部署

#### 阿里云 OSS / 腾讯云 COS

1. 创建存储桶
2. 设置为静态网站托管
3. 上传 `index.html` 文件
4. 获取访问地址

## 项目结构

```
simple-account-book/
├── index.html      # 主页面（整合 HTML、CSS、JS）
├── README.md       # 项目文档
└── .gitignore      # Git 忽略配置
```

## 浏览器兼容性

- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+
- ✅ 移动端浏览器（iOS Safari、Chrome Mobile）

## 未来规划

- [ ] 数据导出功能（CSV/Excel）
- [ ] 数据导入功能
- [ ] 账单编辑功能
- [ ] 自定义分类
- [ ] 月度图表分析
- [ ] 搜索/筛选功能

## 许可证

MIT License

## 联系方式

如有问题或建议，欢迎提 Issue！
