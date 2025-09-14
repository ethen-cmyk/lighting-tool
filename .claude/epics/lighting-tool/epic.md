---
name: lighting-tool
status: backlog
created: 2025-09-14T12:02:47Z
progress: 0%
prd: .claude/prds/lighting-tool.md
github: [Will be updated when synced to GitHub]
---

# Epic: lighting-tool

## Overview

照明行业内容生成桌面应用，整合DeepSeek和NanoBanana API，实现产品图片到小红书笔记内容的批量自动化生成。采用Electron + React + Node.js技术栈，提供跨平台桌面解决方案。

## Architecture Decisions

- **技术栈**: Electron + React + Node.js
  - 跨平台兼容性，支持Windows/macOS
  - 团队熟悉度高，开发效率优先
  - 丰富的生态系统支持
- **数据存储**: 本地SQLite数据库
  - 离线工作能力
  - 轻量级部署
  - 完整的CRUD操作支持
- **API集成模式**: 异步队列处理
  - 支持批量生成的并发控制
  - 错误重试机制
  - 进度跟踪和状态管理

## Technical Approach

### Frontend Components
- 产品管理界面：三级分类树形组件，图片上传组件
- 内容生成界面：批量生成配置面板，实时进度显示
- 内容预览界面：图文组合预览卡片，批量选择操作
- 设置界面：API配置表单，连接测试功能
- 历史记录界面：分页列表，筛选搜索功能

### Backend Services
- **产品管理服务**：产品CRUD API，图片处理和存储
- **场景生成服务**：智能场景元素组合算法，地域场景数据库
- **AI集成服务**：DeepSeek文案生成API封装，NanoBanana图像生成API封装
- **内容管理服务**：生成历史存储，内容导出功能
- **配置管理服务**：API配置存储，连接验证

### Infrastructure
- **本地部署**：单机桌面应用，无需服务器部署
- **数据持久化**：SQLite数据库，支持数据导入导出
- **错误监控**：本地日志记录，错误上报机制
- **更新机制**：自动更新检测，增量更新支持

## Implementation Strategy

- **MVP优先**：核心功能先行，快速验证用户需求
- **模块化开发**：独立的API服务模块，便于测试和扩展
- **渐进式功能**：分阶段交付，持续收集用户反馈
- **性能优化**：后期专门的性能调优阶段

## Tasks Created
- [ ] 001.md - 项目架构搭建 (parallel: true)
- [ ] 002.md - 数据层实现 (parallel: true)
- [ ] 003.md - 产品管理模块 (parallel: false)
- [ ] 004.md - 场景生成引擎 (parallel: false)
- [ ] 005.md - AI服务集成 (parallel: false)
- [ ] 006.md - 用户界面开发 (parallel: false)
- [ ] 007.md - 内容管理系统 (parallel: false)
- [ ] 008.md - 测试与部署 (parallel: false)

Total tasks: 8
Parallel tasks: 2
Sequential tasks: 6
Estimated total effort: 280-330 hours

## Dependencies

- **外部API依赖**：DeepSeek API稳定性，NanoBanana API可用性
- **第三方库依赖**：Electron框架，React生态，SQLite数据库
- **开发工具依赖**：Node.js运行环境，npm包管理
- **设计资源依赖**：UI/UX设计完成，产品分类数据整理

## Success Criteria (Technical)

- **性能基准**：单组内容生成<2分钟，支持5组并发
- **质量标准**：API调用成功率>95%，内容生成通过率>90%
- **稳定性要求**：连续运行4小时无崩溃，内存使用<500MB
- **用户体验**：3步完成核心流程，错误提示清晰友好

## Estimated Effort

- **总体时间线**：12周完整开发周期
- **资源需求**：2名全栈开发工程师
- **关键路径**：AI API集成测试，批量生成性能优化，用户界面完善
- **风险缓解**：API备选方案准备，核心功能优先开发