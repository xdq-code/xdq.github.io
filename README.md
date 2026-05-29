# 云大校园通 🏫

> 云南大学校园便民服务网页 - Instagram风格设计

## 功能特性 ✨

### 🏠 首页
- 校园新闻动态
- 快捷功能入口
- 天气信息展示
- 课程表预览

### 📅 课表查询
- 周课表视图
- 课程详情展示
- 教室位置导航
- 课程时间提醒

### 🍜 食堂菜单
- 各食堂菜单展示
- 热门菜品推荐
- 窗口位置导航
- 今日特价菜品

### 🗺️ 校园地图
- 校园建筑导航
- 自习室位置查询
- 设施分类浏览
- 导航路线指引

### 📞 常用电话
- 行政部门联系方式
- 教务科研电话
- 后勤服务电话
- 紧急求助热线

### 🔍 失物招领
- 寻物启事发布
- 招领信息浏览
- 一键联系功能
- 统计数据展示

## 技术栈 🛠️

- **前端框架**: Jekyll (静态网站生成器)
- **样式**: CSS3 (Instagram风格设计)
- **动画**: CSS Animations + JavaScript
- **部署**: GitHub Pages + GitHub Actions
- **容器**: Docker Compose

## 快速开始 🚀

### 方式一：使用 Docker（推荐）

```bash
# 启动开发服务器
docker-compose up

# 访问 http://localhost:4000
```

### 方式二：本地开发

```bash
# 安装依赖
bundle install

# 启动开发服务器
bundle exec jekyll serve

# 访问 http://localhost:4000
```

## 项目结构 📁

```
├── _config.yml          # Jekyll 配置文件
├── Gemfile              # Ruby 依赖
├── Gemfile.lock         # 依赖锁文件
├── docker-compose.yml   # Docker 配置
├── index.markdown       # 首页
├── schedule.html        # 课表查询
├── canteen.html         # 食堂菜单
├── campus-map.html      # 校园地图
├── contacts.html        # 常用电话
├── lost-found.html      # 失物招领
├── .github/
│   └── workflows/
│       └── deploy.yml   # GitHub Actions 自动部署
```

## 部署说明 🚀

项目已配置 GitHub Actions 自动部署：

1. **主分支 (`main`)**: 存放源代码
2. **GitHub Actions**: 自动编译并部署到 `gh-pages`
3. **访问地址**: https://xdq-code.github.io/

### 手动部署

```bash
# 编译项目
bundle exec jekyll build

# 部署到 gh-pages
git subtree push --prefix _site origin gh-pages
```

## 设计特色 🎨

- **Instagram 风格**: 深色主题 + 渐变色彩
- **毛玻璃效果**: 半透明卡片设计
- **粒子背景**: 动态漂浮粒子效果
- **平滑动画**: 悬停效果、入场动画
- **响应式设计**: 支持移动端浏览

## 贡献指南 🤝

欢迎提交 Issue 和 Pull Request！

## 许可证 📄

MIT License

---

❤️ 云南大学 · 呈贡校区
