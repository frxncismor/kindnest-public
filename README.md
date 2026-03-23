# 🏘️ Kindnest — Private Community Management Platform

> **A web platform to create, manage, and grow private communities — with integrated payments, member communication, and a full administration system.**

[![Status](https://img.shields.io/badge/Status-In%20Development-orange)](https://github.com/frxncismor/kindnest-public)
[![Angular](https://img.shields.io/badge/Angular-17+-DD0031?logo=angular&logoColor=white)](https://angular.io/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Node.js](https://img.shields.io/badge/Node.js-Backend-339933?logo=node.js&logoColor=white)](https://nodejs.org/)

---

## ⚠️ Disclaimer

**This repository contains documentation and project information only. The source code is private. This README serves as a portfolio showcase of the project's architecture, goals, and planned implementation.**

---

## 🚧 Project Status: In Active Development

Kindnest is currently being built. This documentation reflects the planned and partially implemented feature set.

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Core Modules](#-core-modules)
- [Technology Stack](#-technology-stack)
- [Architecture](#-architecture)
- [Development Roadmap](#-development-roadmap)

---

## 🎯 Overview

**Kindnest** is a SaaS platform for creating and managing private, paid communities. An all-in-one tool for community leaders, coaches, educators, and content creators who want to:

- **Monetize access** to their community through subscriptions or one-time payments
- **Communicate with members** through announcements, messaging, and group channels
- **Manage everything** from a single admin dashboard — memberships, permissions, billing, and analytics

The goal: **everything a private community needs, in one place** — without stitching together multiple tools like WhatsApp + PayPal + Google Drive.

---

## 🏗️ Core Modules

### 💳 Payments & Access Control
- Subscription-based membership plans with recurring billing
- One-time payment access tiers
- Automatic member access provisioning on successful payment
- Payment history and billing management for members

### 📢 Communication
- Community announcements and activity feed
- Direct messaging between members and administrators
- Push notifications for important updates
- Event scheduling and member reminders

### 🛠️ Administration System
- Member management dashboard — invite, suspend, and remove members
- Role and permission management (admin, moderator, member)
- Community analytics: member growth, engagement, and revenue metrics
- Customizable community settings and branding

---

## 🚀 Technology Stack

### Frontend
| Technology | Purpose |
|------------|---------|
| **Angular 17+** | SPA framework with standalone components |
| **TypeScript** | Type safety throughout the application |
| **Angular Signals** | Reactive state management |
| **Tailwind CSS** | Utility-first component styling |

### Backend
| Technology | Purpose |
|------------|---------|
| **Node.js** | Server runtime |
| **NestJS** | Structured, scalable API framework |
| **PostgreSQL** | Relational database |
| **Stripe** | Subscription and payment processing |

---

## 🏗️ Architecture

```
┌─────────────────────┐
│    Angular SPA      │
│  (Member Portal +   │
│   Admin Dashboard)  │
└──────────┬──────────┘
           │
     REST API / WS
           │
┌──────────▼──────────┐
│   NestJS Backend    │
│   (API + WebSocket) │
└──────┬──────┬───────┘
       │      │
  ┌────▼────┐ ┌▼───────┐
  │PostgreSQL│ │ Stripe │
  │   DB    │ │Payments│
  └─────────┘ └────────┘
```

---

## 🗺️ Development Roadmap

- [x] Project architecture and planning
- [x] Authentication system (registration, login, JWT sessions)
- [ ] Community creation and configuration
- [ ] Payment integration (Stripe subscriptions)
- [ ] Member management dashboard
- [ ] Communication module (announcements + messaging)
- [ ] Analytics and reporting

---

## 🤝 Note

Kindnest is under active development. For collaboration or questions, feel free to [reach out](https://frxncismor.dev).
