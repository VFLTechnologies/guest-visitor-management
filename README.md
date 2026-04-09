# 🏢 Guest & Visitor Management System

![.NET](https://img.shields.io/badge/.NET-7.0-512BD4?style=flat&logo=dotnet)
![Angular](https://img.shields.io/badge/Angular-16-DD0031?style=flat&logo=angular)
![SignalR](https://img.shields.io/badge/SignalR-Real--time-00BFFF?style=flat)
![Azure](https://img.shields.io/badge/Azure-Cloud-0078D4?style=flat&logo=microsoftazure)
![License](https://img.shields.io/badge/License-MIT-green)

> Digital visitor check-in system with QR code passes, real-time occupancy tracking & compliance reports.  
> Built by **[VFL Technologies](https://www.upwork.com/agencies/1610599658065547264/)** | Indore, India

---

## 📌 Overview

Replaces paper-based visitor registers with a fully digital, QR-code-powered check-in system. Guests pre-register online, receive a unique QR pass, and check in at reception via scan. Hosts are notified instantly. Admins see live occupancy and can generate compliance reports on demand.

**Outcome delivered:**
- ✅ Check-in time reduced to 3 seconds
- ✅ 100% digital visitor audit trail
- ✅ Zero paper registers
- ✅ Instant emergency headcount reports

---

## ✨ Features

| Module | Description |
|--------|-------------|
| 📝 Pre-Registration | Web form for guests — name, host, purpose, expected time |
| 📱 QR Pass | Auto-generated QR code sent to guest email/SMS |
| 🔍 QR Check-in | Scan at reception — instant check-in logged |
| 📊 Live Dashboard | Real-time occupancy via SignalR (no page refresh) |
| 🔔 Host Notification | Automatic email/SMS to host when guest arrives |
| 📷 Photo Capture | Optional photo on entry stored in Azure Blob |
| 📋 Guest Reports | Filter by date, host, department, event — export PDF/Excel |
| 🚫 Watchlist | Blacklist management — alerts security if flagged visitor arrives |
| 🏢 Multi-location | Single deployment supports multiple office/venue locations |

---

## 🛠 Tech Stack

| Layer | Technology |
|-------|-----------|
| **Backend** | ASP.NET Core 7, C#, Web API, Entity Framework Core |
| **Real-time** | SignalR (live occupancy updates without page refresh) |
| **Frontend** | Angular 16, TypeScript, Bootstrap 5 |
| **Database** | SQL Server 2019, Stored Procedures, T-SQL |
| **Cloud** | Azure App Service, Azure Blob Storage (photos) |
| **Auth** | JWT Bearer Token, Role-based (Admin / Reception / Host) |
| **Notifications** | SendGrid (email), Twilio (SMS) |
| **Reports** | iTextSharp (PDF), EPPlus (Excel) |

---

## 🏗 Project Structure

```
guest-visitor-management/
├── GuestManagement.API/           # ASP.NET Core Web API
│   ├── Controllers/
│   │   ├── VisitorsController.cs
│   │   ├── CheckInController.cs
│   │   ├── ReportsController.cs
│   │   └── WatchlistController.cs
│   ├── Hubs/
│   │   └── OccupancyHub.cs        # SignalR hub for real-time updates
│   ├── Models/
│   │   ├── Visitor.cs
│   │   ├── VisitLog.cs
│   │   ├── QrPass.cs
│   │   └── WatchlistEntry.cs
│   ├── Services/
│   │   ├── IVisitorService.cs
│   │   ├── IQrService.cs
│   │   └── INotificationService.cs
│   └── Data/
│       └── GuestDbContext.cs
├── GuestManagement.Angular/       # Angular 16 Frontend
│   └── src/app/
│       ├── pre-registration/
│       ├── check-in-desk/
│       ├── live-dashboard/
│       ├── guest-reports/
│       └── watchlist/
├── screenshots/
└── README.md
```

---

## 📸 Screenshots

| Reception Desk | Live Occupancy Dashboard |
|----------------|--------------------------|
| ![Desk](screenshots/reception-desk.png) | ![Live](screenshots/live-dashboard.png) |

| Guest Pre-Registration | Compliance Report |
|------------------------|-------------------|
| ![Register](screenshots/pre-registration.png) | ![Report](screenshots/compliance-report.png) |

---

## 🚀 Getting Started

```bash
git clone https://github.com/VFLTechnologies/guest-visitor-management.git
cd GuestManagement.API
dotnet restore
dotnet ef database update
dotnet run
```

```bash
cd GuestManagement.Angular
npm install
ng serve
```

---

## 📧 Contact

**VFL Technologies** — Full Stack .NET Core & Azure Agency  
📍 Indore, Madhya Pradesh, India  
🔗 [Upwork Profile](https://www.upwork.com/agencies/1610599658065547264/)
