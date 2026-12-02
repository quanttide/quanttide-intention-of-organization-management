# 组织信息公开网站意图

## 背景

组织档案（data/profile/）已建立完整的目录结构（qttech/qtacademy/qtalliance），但档案数据只在 Git 仓库中，对外不可见。需要一个公开网站展示组织信息。

## 目标

1. **治理透明化**：将组织架构、职级体系、管理团队公开披露，建立信任
2. **数据与展示分离**：档案（Markdown）是唯一事实源，网站只是展示层
3. **标准化组织管理**：统一的目录结构让不同组织可对比、可维护
4. **品牌建设**：组织本身成为可对外展示的品牌资产
5. **可追溯性**：Git 管理所有变更，每次组织调整都有记录

## 实现

### 数据层

- 每个组织一个文件夹（qttech/qtacademy/qtalliance）
- 每个组织包含：index.md（定位）、structure/（结构）、institution/（制度）
- 结构化数据：部门设置（department.md）、职级体系（rank.md）、职务信息（title.md）

### 展示层

- React + Vite + TypeScript 技术栈
- 可复用组件：OrgTree（组织结构树）、DepartmentCard（部门卡片）、RankTable（职级表）
- 路由使用档案定义的名称（/orgs/qttech、/orgs/qtacademy、/orgs/qtalliance、/orgs/qtinstitute）
- 部署：OSS + CDN（lite.org.cloud.quanttide.com；原 org.quanttide.com 已下线）

### 发布

- v0.1.1：实现四个页面（首页、公司、实训基地、联盟）
- v0.1.2：删除关联章节，调整导航顺序（联盟、公司、实训基地）
- 承办改组（2026-12）：qtorg 站点整体迁入 qtcloud-org 的 lite（`src/lite`），发布走 `lite/*` tag

## 建设路径

1. **数据层先行**：先在 data/profile/ 建立结构化档案
2. **展示层跟进**：用 React 搭建网站，从档案读取数据
3. **迭代优化**：UI 优化、组件抽象、交互改进
4. **持续发布**：每次变更都版本化，通过 CI/CD 自动部署