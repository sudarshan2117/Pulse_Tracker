# 🚀 ActivityTracker - Professional Computer Activity Monitoring

[![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?style=for-the-badge&logo=.net)](https://dotnet.microsoft.com/)
[![Windows](https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://www.microsoft.com/windows)
[![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![License](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](LICENSE)
[![Version](https://img.shields.io/badge/Version-1.0.0-blue.svg?style=for-the-badge)](https://github.com/yourusername/ActivityTracker/releases)

> **Professional-grade computer activity monitoring system with real-time tracking, offline capabilities, and comprehensive reporting.**

---

## 📋 Table of Contents

- [✨ Features](#-features)
- [🎯 Overview](#-overview)
- [🛠️ Installation](#️-installation)
- [🚀 Quick Start](#-quick-start)
- [📊 Dashboard & Reports](#-dashboard--reports)
- [🔧 Configuration](#-configuration)
- [📁 Project Structure](#-project-structure)
- [🔐 Security](#-security)
- [📈 Monitoring Capabilities](#-monitoring-capabilities)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)

---

## ✨ Features

### 🎯 **Core Monitoring**
- **📱 Real-time Application Tracking** - Monitor active applications and window titles
- **⏱️ Session Management** - Track screen time, idle time, and lock time
- **⌨️ Key Press Analysis** - Detect extended key holding patterns
- **🔌 USB Device Monitoring** - Track external device connections
- **🌐 Network Activity** - Monitor connectivity changes

### 🔄 **Advanced Capabilities**
- **📴 Offline Support** - Local data storage when internet unavailable
- **🔄 Auto-Sync** - Automatic data synchronization when online
- **📊 Comprehensive Reporting** - Detailed CSV reports with productivity analysis
- **🔐 Password Protection** - Secure installation/uninstall process
- **🎨 Professional UI** - Modern installer with validation

### 🛡️ **Security & Reliability**
- **🔒 Password Validation** - Strong password requirements (8+ chars, letters, numbers, symbols)
- **📝 Audit Logging** - Detailed activity logs
- **🔄 Retry Mechanisms** - Robust error handling with Polly
- **💾 Data Persistence** - Registry and database storage

---

## 🎯 Overview

ActivityTracker is a professional Windows desktop application designed for comprehensive computer activity monitoring. It runs silently in the system tray, automatically tracking user behavior and providing detailed insights into productivity patterns.

### 🎪 **Key Highlights**

| Feature | Description |
|---------|-------------|
| **🔄 Auto-Start** | Runs automatically on system startup |
| **📱 Real-time Tracking** | Monitors applications, idle time, key presses |
| **🌐 Cloud Sync** | MySQL database integration with offline support |
| **📊 Analytics** | Comprehensive reporting and productivity metrics |
| **🔐 Security** | Password-protected installation/uninstall |

---

## 🛠️ Installation

### 📋 **Prerequisites**

- **Windows 10/11** (64-bit)
- **.NET 8.0 Runtime**
- **Internet Connection** (for initial setup)

### 🚀 **Installation Steps**

1. **Download the latest release**
   ```bash
   # Clone the repository
   git clone https://github.com/yourusername/ActivityTracker.git
   cd ActivityTracker
   ```

2. **Build the application**
   ```bash
   # Build in Release mode
   dotnet build -c Release
   
   # Publish for Windows
   dotnet publish -c Release -r win-x64 --self-contained
   ```

3. **Run the installer**
   - Execute `PulseTracker_Professional_Setup.exe`
   - Follow the installation wizard
   - Set up your installation password

### 🔐 **Password Requirements**

Your installation password must meet these criteria:
- ✅ **Minimum 8 characters**
- ✅ **At least 1 letter**
- ✅ **At least 1 number**
- ✅ **At least 1 symbol** (!@#$%^&* etc.)

**Example valid passwords:**
- `MyPass123!` ✅
- `Secure2024@` ✅
- `StrongP@ss1` ✅

---

## 🚀 Quick Start

### 1️⃣ **First Run**
```bash
# The application starts automatically in system tray
# No manual intervention required
```

### 2️⃣ **Access Reports**
- **Right-click** the system tray icon
- Select **"Report"** to generate comprehensive reports
- Reports are saved in the `Reports/` folder

### 3️⃣ **Monitor Activity**
- Application automatically tracks:
  - Active applications and usage time
  - Screen time vs idle time
  - Key press patterns
  - USB device connections

---

## 📊 Dashboard & Reports

### 📈 **Report Types**

| Report Type | Description | Format |
|-------------|-------------|--------|
| **Application Usage** | Detailed app usage statistics | CSV |
| **Session Summary** | Daily session metrics | CSV |
| **Productivity Analysis** | Productivity scoring and insights | CSV |
| **External Activities** | USB and network events | CSV |

### 📊 **Sample Report Structure**

```csv
Report Type: Application Usage Report
Date Range: 2024-01-15 to 2024-01-15
Generated: 2024-01-15 14:30:25
User: JohnDoe
System: DESKTOP-ABC123

UserId,SystemName,Date,ApplicationName,ApplicationPath,ApplicationType,WindowTitle,StartTime,EndTime,DurationInSeconds,TimeSpent,ProductivityScore
1,DESKTOP-ABC123,2024-01-15,Visual Studio Code,C:\Users\John\AppData\Local\Programs\Microsoft VS Code\Code.exe,Executable,README.md - ActivityTracker,09:00:00,09:45:00,2700,00:45:00,85
```

### 🎯 **Productivity Metrics**

- **Screen Time** - Total active computer time
- **Idle Time** - Periods of inactivity
- **Lock Time** - Screen lock duration
- **Productive Time** - Calculated productive periods
- **Key Press Breaks** - Extended key holding detection

---

## 🔧 Configuration

### 🗄️ **Database Configuration**

The application connects to a MySQL database with the following settings:

```csharp
// Connection string in ActivityTrackerContext.cs
"server=193.203.184.216;port=3306;user=u911224797_pulseneww;password=1dMyv&x];database=u911224797_pulseneww"
```

### 📁 **File Structure**

```
ActivityTracker/
├── 📁 ActivityTracker/          # Main application
│   ├── 📁 Models/              # Data entities
│   ├── 📁 Services/            # Business logic
│   ├── 📁 Tracking/            # Activity monitors
│   ├── 📁 Helpers/             # Utility classes
│   ├── 📁 Data/                # Database context
│   ├── 📁 Forms/               # Debug interface
│   ├── 📁 Migrations/          # Database schema
│   └── 📁 Resources/           # Application assets
├── 📁 Reports/                 # Generated reports
├── 📁 Logs/                    # Activity logs
└── 📄 README.md               # This file
```

### ⚙️ **Auto-Start Configuration**

The application automatically configures Windows startup:

```registry
HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run\ActivityTracker
```

---

## 📁 Project Structure

### 🏗️ **Core Components**

| Component | Purpose | Key Files |
|-----------|---------|-----------|
| **📱 Main Application** | Entry point and system tray | `Program.cs` |
| **🗄️ Data Models** | Database entities | `Models/*.cs` |
| **🔧 Services** | Business logic | `Services/*.cs` |
| **📊 Tracking** | Activity monitors | `Tracking/*.cs` |
| **🛠️ Helpers** | Utility functions | `Helpers/*.cs` |
| **🗃️ Database** | Data access layer | `Data/ActivityTrackerContext.cs` |

### 🔍 **Key Files Overview**

```csharp
// Main entry point
Program.cs                    // Application startup and system tray

// Data models
Models/User.cs               // User information
Models/ApplicationUsage.cs   // Application tracking data
Models/SessionLog.cs         // Session statistics
Models/InstallationPassword.cs // Password management

// Services
Services/DbManager.cs         // Database operations
Services/EnhancedReportService.cs // Report generation
Services/InstallationManager.cs // Installation handling

// Tracking
Tracking/SessionManager.cs    // Session management
Tracking/AppTracker.cs       // Application monitoring
Tracking/IdleTracker.cs      // Idle time detection
Tracking/KeyPressTracker.cs  // Key press analysis

// Helpers
Helpers/FileHelper.cs        // File operations
Helpers/NetworkMonitor.cs    // Network connectivity
```

---

## 🔐 Security

### 🔒 **Password Protection**

- **Installation Password** - Required for uninstall
- **Strong Validation** - 8+ characters, letters, numbers, symbols
- **Attempt Limiting** - 3 attempts maximum
- **Secure Storage** - Registry and database encryption

### 🛡️ **Data Security**

- **Local Storage** - Offline data in JSON format
- **Database Encryption** - MySQL with secure connections
- **Audit Logging** - Comprehensive activity logs
- **Secure Sync** - Encrypted data transmission

### 🔍 **Privacy Features**

- **Local Processing** - Data processed on user machine
- **Optional Sync** - User controls data synchronization
- **Secure Storage** - Encrypted local storage
- **Clean Uninstall** - Complete data removal

---

## 📈 Monitoring Capabilities

### 🎯 **Real-time Tracking**

| Metric | Description | Detection Method |
|--------|-------------|------------------|
| **Application Usage** | Active applications and time spent | Windows API calls |
| **Screen Time** | Total active computer time | Session monitoring |
| **Idle Time** | Periods of inactivity | Last input detection |
| **Lock Time** | Screen lock duration | Session switch events |
| **Key Presses** | Extended key holding | Async key state |
| **USB Events** | Device connections | WMI monitoring |

### 📊 **Data Collection**

```csharp
// Sample data structure
{
  "UserId": 1,
  "ApplicationName": "Visual Studio Code",
  "ApplicationPath": "C:\\Users\\John\\AppData\\Local\\Programs\\Microsoft VS Code\\Code.exe",
  "WindowTitle": "README.md - ActivityTracker",
  "StartTime": "2024-01-15T09:00:00",
  "EndTime": "2024-01-15T09:45:00",
  "DurationInSeconds": 2700,
  "ProductivityScore": 85
}
```

### 🔄 **Offline Capabilities**

- **Local Storage** - JSON files in `OfflineLogs/` folder
- **Auto-Sync** - Automatic upload when online
- **Data Integrity** - Transaction-based storage
- **Conflict Resolution** - Timestamp-based merging

---

## 🤝 Contributing

We welcome contributions! Please follow these steps:

### 🔧 **Development Setup**

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/ActivityTracker.git
   cd ActivityTracker
   ```

2. **Install dependencies**
   ```bash
   dotnet restore
   ```

3. **Build the project**
   ```bash
   dotnet build
   ```

### 📝 **Contribution Guidelines**

- **Fork** the repository
- **Create** a feature branch (`git checkout -b feature/amazing-feature`)
- **Commit** your changes (`git commit -m 'Add amazing feature'`)
- **Push** to the branch (`git push origin feature/amazing-feature`)
- **Open** a Pull Request

### 🐛 **Reporting Issues**

Please use the [GitHub Issues](https://github.com/yourusername/ActivityTracker/issues) page to:

- Report bugs
- Request features
- Ask questions
- Share feedback

---

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

### 📋 **License Summary**

```
MIT License

Copyright (c) 2024 ActivityTracker

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.
```

---

## 🙏 Acknowledgments

- **Microsoft** - .NET Framework and Windows APIs
- **Entity Framework** - Database ORM
- **MySQL** - Database system
- **Inno Setup** - Professional installer
- **Community** - All contributors and users

---

## 📞 Support

- **📧 Email**: support@activitytracker.com
- **🐛 Issues**: [GitHub Issues](https://github.com/yourusername/ActivityTracker/issues)
- **📖 Documentation**: [Wiki](https://github.com/yourusername/ActivityTracker/wiki)
- **💬 Discussions**: [GitHub Discussions](https://github.com/yourusername/ActivityTracker/discussions)

---

<div align="center">

**Made with ❤️ for professional activity monitoring**

[![GitHub stars](https://img.shields.io/github/stars/yourusername/ActivityTracker?style=social)](https://github.com/yourusername/ActivityTracker)
[![GitHub forks](https://img.shields.io/github/forks/yourusername/ActivityTracker?style=social)](https://github.com/yourusername/ActivityTracker)
[![GitHub issues](https://img.shields.io/github/issues/yourusername/ActivityTracker)](https://github.com/yourusername/ActivityTracker/issues)

</div>
