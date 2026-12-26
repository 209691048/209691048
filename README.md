# Hi, I'm Luzhiyong 👋


## 关于我

你好，我是一名计算机科学与技术专业学生。

目前正在学习：

- C/C++程序设计
- java开发
- Web前后端开发
- 人工智能应用

## 我的兴趣方向

目前比较感兴趣的方向：

- 人工智能
- 大模型应用开发
- 软件工程实践
- 前端开发
- 后端开发
- 游戏开发
  
# 项目经历

## 项目经历

### 知芽 · AI 亲子绘本共读与阅读启蒙系统

基于领域知识增强的 AI 亲子绘本共读系统，面向 3–6 岁幼儿家庭，提供从选书、共读、互动到阅读记录与家庭创作的完整闭环。

**时间 / 角色**：2026.10 – 2026.12 · 团队项目（10 人）· 视觉与品牌 / 交互原型 / 展示材料

主要技术：

- Vue 3、Vite
- FastAPI、SQLite
- 阿里云百炼 Qwen（qwen3.8-flash）
- Figma、HTML/CSS
- GitHub Actions、Docker

项目功能：

- 家长端：儿童档案、绘本馆、亲子共读、阅读小结与成长记录
- 芽芽 Agent：结合当前页提问、接住孩子短回答、跨会话记忆、绘本推荐
- 家庭创作：AI 原创 / 续写、逐页插画、家长审核
- 管理中心：馆藏版本、知识库、授权、调用记录与费用
- 桌面端与手机端统一账号；可选 4.3C 离线阅读硬件

我的工作：

- 统一芽芽形象与视觉规范（logo、配色、页面示意），产出 Figma 移动端原型与后台 HTML 原型
- 完成 Alpha 14 页答辩 PPT、Beta 15 页产品介绍 PPT，以及 4 分 19 秒 Vlog
- 维护博客与图源规范（图号、图注、封面与截图处理）

仓库：https://github.com/MumLauds/202610-zhiya

---

### 拾光账本 · Pocket Days

基于 Python + Streamlit 的轻量级本地记账 Web 应用，支持收支记录、筛选统计与图表。

**时间 / 角色**：2026.11 · 现场编程作业（10 人小组）· 筛选模块与测试

主要技术：

- Python 3.10+
- Streamlit、pandas、Altair
- JSON 本地存储
- unittest / pytest

项目功能：

- 收支总览、记一笔、收支明细
- 按日期、类型、类别、金额组合筛选与统计
- 收支趋势与支出分类图表
- 编辑删除、CSV 导出、Windows 免安装包

我的工作：

- 实现 `filter_records` 组合筛选模块（日期区间、收支类型、类别、金额范围，含参数校验与排序）
- 编写对应单元测试（unittest 子测试），补充界面截图
- 按模块分工提交，参与 10 人小组的现场编程协作

仓库：https://github.com/platforzation/20261107-personal-account-book

---

### 校园寻物 · 校园失物招领 Web 系统

基于原生 HTML/CSS/JavaScript 的校园失物招领 Web 系统，数据保存在浏览器 localStorage。

**时间 / 角色**：2026.09 – 2026.10 · 结对项目（2 人）· 主仓库与核心流程

主要技术：

- HTML5、CSS3、JavaScript
- localStorage
- Node.js 自动化测试
- GitHub Actions、GitHub Pages

项目功能：

- 发布寻物 / 招领信息，浏览、关键词搜索与类型筛选
- 查看详情、查看 / 一键复制联系方式
- “我的发布”：编辑、删除本人信息
- “已找到 / 已归还”状态、卡片淡化、3 分钟内可撤销

我的工作：

- 创建并维护主仓库，搭建项目初始结构
- 实现基础页面、数据读写及发布 / 浏览 / 搜索 / 详情核心流程
- 编写初始测试，负责功能集成、主分支维护与项目说明
- 与队友按分支 + Pull Request 协作，跟进 GitHub Actions 修复

仓库：https://github.com/209691048/102401118-102401115

预览：https://209691048.github.io/102401118-102401115/

---

### 一箭又一箭 · Arrow Puzzle Game

基于 Python + Pygame 的箭头解谜小游戏，使用 ChatGPT 作为 AIGC 辅助开发工具。

**时间 / 角色**：2026.09 · 个人项目 · 独立开发

主要技术：

- Python 3.12
- Pygame 2.6.1
- ChatGPT（AIGC 辅助）
- Git、GitHub

项目功能：

- 3 个关卡、四方向箭头、路径阻挡检测、箭头飞出动画
- 错误次数、成功 / 失败状态、重新开始、背景音乐
- 启动时关卡可解性检查，保证每关至少存在一种通关顺序

我的工作：

- 完成需求拆解、程序实现、测试与 README
- 采用“AIGC 辅助实现 → 实际运行 → 人工修改 → 再测试”的开发流程
- PSP 记录：预估 15 小时，实际 19 小时

仓库：https://github.com/209691048/Arrow_Puzzle_Game

---

### Flux Image Generator

基于 Hugging Face API 的 AI 图像生成网页，接入 FLUX.1-RealismLora 模型。

**时间 / 角色**：2026.09 · 个人项目 · 独立开发

主要技术：

- Python、Flask
- Hugging Face API / Gradio Client
- HTML、CSS、JavaScript

项目功能：

- 输入英文 Prompt，调节采样步数、CFG、图片尺寸与 LoRA 强度
- 调用 FLUX 模型生成 1024×1024 图像
- 展示生成结果与 API 调用记录

我的工作：

- 完成前后端接口与页面交互，处理 CORS、SSL 证书、超时与认证问题
- 提示词按“主体 + 场景 + 光线 + 镜头参数 + 质感词”组织，持续对比生成效果
- 同步整理 GitHub 个人主页


## 技能

Programming:

- C++
- Java

Tools:

- Git
- GitHub
- VS Code
- intellij idea


## 未来规划

未来三年计划：

1. 提升软件开发能力
2. 学习人工智能相关技术
3. 完成更多工程项目
4. 为就业做好准备


---

感谢访问我的 GitHub！
