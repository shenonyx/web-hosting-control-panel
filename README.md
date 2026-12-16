# 网站托管控制面板 · Web Hosting Control Panel

> 自研多用户主机控制面板 — 网站、域名、数据库、SSL 与账单，全部自助管理。  
> A custom multi-user hosting control panel — sites, domains, databases, SSL, and billing, fully self-service.

**⚠️ 展示仓库 · Showcase only** — 本仓库仅展示项目详情，不包含可运行的源代码。完整源码需购买商业授权。  
This repository is a showcase only and contains no runnable source code. Full source is available under a commercial license.

---

## 概览 · Overview

A cPanel-style hosting control panel built from scratch: a polished web UI paired with a server agent that provisions real websites on a Linux server. One super admin manages everything; customer admins see only their own assigned sites.

## 功能 · Features

- **Multi-user roles** — super admin plus scoped customer admins
- **Website provisioning** — create sites with document roots and per-site configuration
- **Domain connection** — nameserver or A-record onboarding with readiness checks
- **SSL automation** — automatic certificate issuance and renewal
- **Databases** — database/user management with a bundled web database manager
- **WordPress manager** — one-click install and site overview
- **Billing & plans** — plan tiers, orders, mark-paid activation, and plan-gated features
- **Metrics** — per-site usage and server health views
- **Suspend / unsuspend** — instant site suspension from the panel
- **Bot protection** — per-site browser-challenge toggle, on by default for new sites
- **Multilingual UI** — English, Urdu, Arabic, and Hindi with full RTL support

## 技术栈 · Tech Stack

React · TypeScript · Node.js server agent · Nginx · MariaDB · Let's Encrypt automation

## 界面预览 · Screenshots

![网站列表 · Websites overview](screenshots/01-websites.png)

*网站列表 · Websites overview*

![站点工具 · Per-site tools](screenshots/02-site-tools.png)

*站点工具 · Per-site tools*

![套餐与账单 · Plans & billing](screenshots/03-plans.png)

*套餐与账单 · Plans & billing*

> 界面为产品示意，数据为示例。Screens show the product UI with sample data. A live demo is available on request to serious buyers.

## 用户角色 · User Roles

| 角色 Role | 权限 Access |
|---|---|
| 超级管理员 Super admin | Every site, customer, plan and server setting |
| 客户管理员 Customer admin | Only their own assigned websites |
| 客户 Customer | Order plans, connect domains, manage their sites |

## 商业授权包含 · What a Commercial License Includes

- ✅ 完整源代码 · Full source code of the product
- ✅ 部署协助 · Deployment on your server, configured and tested
- ✅ 品牌定制 · Your name, logo, colours and domain
- ✅ 功能定制 · Feature changes agreed before delivery
- ✅ 交付后支持 · Post-delivery support period agreed in writing

> 交付时间与支持期限按项目商定。Delivery timeline and support period are agreed per project before payment.

## 常见问题 · FAQ

**可以先看演示吗？Can I see a live demo?**
可以。认真买家可索取在线演示。Yes — a live demo is available on request to serious buyers.

**价格如何确定？How is pricing decided?**
按授权范围与定制需求报价，付款前书面确认。Quoted by license scope and customization, confirmed in writing before payment.

**可以按我的需求修改吗？Can it be customized?**
可以，品牌、语言与功能均可定制。Yes — branding, language and features can all be tailored.

**购买后代码归我使用吗？What do I receive after purchase?**
完整源码与部署，授权范围以书面协议为准。Full source and deployment; exact license scope is set out in the written agreement.

## 商业授权 · Commercial License

© 山. All rights reserved. Viewing this showcase is permitted; copying, using, reselling, or redistributing any part of this project without a paid commercial license is prohibited. See `LICENSE-NOTICE`.

📩 Contact for licensing: **GitHub profile (open an issue on any repository, or contact via GitHub)**
