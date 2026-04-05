# 🏛️ A CRM Application for Banquet Hall Booking

![Salesforce](https://img.shields.io/badge/Salesforce-00A1E0?style=for-the-badge&logo=salesforce&logoColor=white)
![Apex](https://img.shields.io/badge/Apex-FF6D00?style=for-the-badge&logo=salesforce&logoColor=white)
![Lightning](https://img.shields.io/badge/Lightning-032D60?style=for-the-badge&logo=salesforce&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

---

## 📌 Overview

A **Salesforce-based CRM Application** designed to streamline the end-to-end process of managing banquet hall reservations. The system handles everything from client inquiries and hall availability checks to automated billing and real-time analytics — built entirely on the Salesforce platform.

> **Domain:** Hospitality | **Platform:** Salesforce | **Type:** CRM Application

---

## 🎯 User Story

> *As a booking coordinator at the Banquet Hall, I want to efficiently manage client bookings, coordinate events, and automate billing so that I can provide seamless service for weddings, corporate gatherings, and special occasions.*

---

## ✨ Features

- 🔍 **Availability Check** — Flow to prevent double bookings by checking date and time conflicts
- 🧾 **Automated Billing** — Apex Trigger auto-creates billing records upon Banquet Hall creation
- 📋 **Record Types** — Separate workflows for **Official Bookings** and **Celebrations**
- 🎨 **Custom Page Layouts** — Tailored views for different event types
- ✅ **Validation Rules** — Data integrity checks on all critical fields
- 📊 **Reports & Dashboards** — Real-time booking and billing analytics
- 🏗️ **Master-Detail Relationship** — Billing linked directly to Banquet Hall records
- 💡 **Formula Fields** — Auto-calculated amounts for entertainment, food, and decoration

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Salesforce Lightning Experience |
| Database | Salesforce Cloud |
| Automation | Flow Designer |
| Backend Logic | Salesforce Apex (Triggers) |
| Analytics | Reports & Dashboards |

---

## 🗂️ Data Model

| Object | Type | Description |
|---|---|---|
| `Banquet_Hall__c` | Custom Object | Hall details — capacity, type, contact, availability |
| `Booking__c` | Custom Object | Client booking records linked to hall |
| `Billing__c` | Custom Object | Auto-generated billing linked to Banquet Hall |

---

## 📁 Project Structure

```
BanquetHallCRM/
│
├── 1. Ideation Phase/
├── 2. Requirement Analysis/
├── 3. Project Design Phase/
├── 4. Project Planning Phase/
├── 5. Project Development Phase/
├── 6. Project Documentation/
└── 7. Project Demonstration/
```

---

## 🚀 Milestones Completed

| # | Milestone | Status |
|---|---|---|
| 1 | Salesforce Developer Account Setup | ✅ Done |
| 2 | Object Creation (3 Objects) | ✅ Done |
| 3 | Tabs Creation | ✅ Done |
| 4 | Lightning App — Banquet Hall Booking | ✅ Done |
| 5 | Fields & Relationships (15 Activities) | ✅ Done |
| 6 | Page Layouts (Official Booking & Celebrations) | ✅ Done |
| 7 | Record Types (Official Booking & Celebrations) | ✅ Done |
| 8 | Validation Rules | ✅ Done |
| 9 | Flow — Booking Availability Check | ✅ Done |
| 10 | Apex Trigger — Automated Billing Creation | ✅ Done |
| 11 | Reports — Summary Report | ✅ Done |
| 12 | Dashboards — Booking Overview Dashboard | ✅ Done |

---

## ⚙️ How to Deploy

**Step 1** — Create a Salesforce Developer Account
```
https://developer.salesforce.com/signup
```

**Step 2** — Log in to your Salesforce Org and open Setup

**Step 3** — Follow the milestone steps in [`DOCUMENTATION.md`](./6.%20Project%20Documentation/DOCUMENTATION.md) to configure:
- Objects, Tabs, Lightning App
- Fields & Relationships
- Page Layouts & Record Types
- Validation Rules, Flows, Triggers
- Reports & Dashboards

**Step 4** — Assign the **System Administrator** profile to your user

**Step 5** — Launch the **Banquet Hall Booking** Lightning App from the App Launcher

---

## 📊 Skills Used

| Skill | Usage |
|---|---|
| **Salesforce** | Core platform — UI, data, user management |
| **Salesforce Apex** | Trigger for automated billing creation |
| **Data Modelling** | Custom objects, relationships, schema design |
| **Flow Designer** | Booking date & time availability check |
| **Process Automation** | Record-triggered flows, workflow automation |
| **Data Validation** | Validation rules for data integrity |
| **Reports** | Summary reports for booking analytics |
| **Dashboards** | Real-time visual analytics for management |

---

## 👥 Team

| Role | Responsibility |
|---|---|
| Salesforce Developer | Apex Trigger, custom logic |
| Admin / Configurator | Flows, validation rules, page layouts |
| Data Modeler | Object design, relationships, schema |
| QA / Tester | Testing, UAT, data validation |

---

## 🔗 Project Links

| Resource | Link |
|---|---|
| 🎥 Demo Video | *Coming Soon — Request Team Lead to update* |
| 💻 GitHub Repository | *Coming Soon — Request Team Lead to update* |
| 📄 Documentation | [`DOCUMENTATION.md`](./6.%20Project%20Documentation/DOCUMENTATION.md) |

---

## 🔮 Future Scope

- 📱 Mobile CRM integration
- 🤖 AI-based demand prediction and pricing
- 📲 WhatsApp / SMS automated alerts
- 💳 Online payment gateway integration
- 🏢 Multi-venue / multi-branch support
- 📅 Visual calendar for slot management

---

> *Developed as part of the Salesforce CRM Hospitality Domain Training Program* 🙏
