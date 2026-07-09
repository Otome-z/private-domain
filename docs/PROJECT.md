# 私域小程序

## What This Is

这是一个面向私域业务的新项目，包含微信小程序前端、后端 API，以及用于管理后台、移动端和 H5 场景的 Web 应用。
项目目前处于初始化阶段，核心工程结构和需求边界仍在建立中。

## Core Value

为私域运营提供小程序、管理后台和后端 API 一体化基础，支撑后续业务能力快速落地。

## 技术栈

| 层 | 技术 |
|----|------|
| 后端 | Elysia.js + Bun，后端 API |
| 小程序 | 微信小程序，目录待确认 |
| Web | Nuxt 4 SPA，用于管理后台 + 移动端 + H5 |
| 数据库 | 待定 |
| 部署 | 待定 |

## 约束

- **项目结构**: 目标结构包含 `api/` 和 `web/`。
- **后端约束**: `api/` 用于 Elysia.js + Bun 后端 API。
- **Web 约束**: `web/` 用于 Nuxt 4 SPA，覆盖管理后台、移动端和 H5。
- **小程序约束**: 产品前端包含微信小程序，具体目录和框架约定待确认。
- **工作流偏好**: LJZ 使用 `quality` 模型策略和 `milestone` Git 分支策略。

## 已有功能（从代码库推断）

### 已落地（Validated）

- [ ] 暂无已落地业务功能。

### 计划中（Active）

- [ ] 搭建新项目基础结构：微信小程序前端、Elysia.js + Bun 后端 API、Nuxt 4 SPA。

### 不做（Out of Scope）

- 暂无明确排除范围。

## Key Decisions

| 决策 | 原因 | 状态 |
|------|------|------|
| 使用 Elysia.js + Bun 构建后端 API | 用户指定后端技术栈 | Accepted |
| 使用 Nuxt 4 SPA 承载管理后台、移动端和 H5 | 用户指定 Web 端技术栈和用途 | Accepted |
| 使用 `api/` 和 `web/` 作为目标顶层目录 | 用户指定项目结构 | Accepted |
| LJZ 模型策略使用 `quality` | 用户选择 `A3` 中的 `A` | Accepted |
| LJZ Git 策略使用 `milestone` | 用户选择 `A3` 中的 `3` | Accepted |

---
*Last updated: 2026-07-09 after $ljz-init*
