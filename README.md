# Data-Driven Reminder & Email Automation

[![Automation Anywhere](https://img.shields.io/badge/Automation%20Anywhere-RPA-blue)](https://www.automationanywhere.com/)
[![Status](https://img.shields.io/badge/Status-V1%20Complete-success)](#development-roadmap)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

> A data-driven RPA workflow built with Automation Anywhere to automate scheduled email reminders from structured spreadsheet data.

---

## 📌 Overview

**Data-Driven Reminder & Email Automation** is an RPA workflow that processes scheduled reminder records from Google Sheets, determines whether each reminder is due, sends an automated email notification, and updates the corresponding reminder status.

The project demonstrates a fundamental business automation pattern:

**Read → Evaluate → Decide → Execute → Update**

---

## 🎯 Problem Statement

Managing multiple scheduled reminders manually can become repetitive and error-prone.

This automation reduces repetitive manual work by automatically:

- Reading reminder records
- Evaluating scheduled timestamps
- Checking reminder status
- Sending notifications when reminders are due
- Updating the processed record

---

## ⚙️ Workflow

```text
                    Google Sheets
                         │
                         ▼
                Read Reminder Records
                         │
                         ▼
                Process Each Record
                         │
                         ▼
              Check Reminder Status
                         │
                  ┌──────┴──────┐
                  │             │
               Sent          Pending
                  │             │
                  ▼             ▼
                Skip      Check Timestamp
                                │
                         ┌──────┴──────┐
                         │             │
                      Future         Due
                         │             │
                         ▼             ▼
                       Skip       Send Email
                                      │
                                      ▼
                              Update Status
                               Pending → Sent
```

---

## ✨ V1 Features

- Spreadsheet-based reminder management
- Table-based record processing
- Multiple-record processing using loops
- Reminder timestamp comparison
- Pending/Sent state handling
- Automated email notifications
- Automatic reminder status updates
- Conditional workflow execution
- Date and time processing
- Google Sheets integration

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| **Automation Anywhere** | RPA workflow and bot execution |
| **Google Sheets** | Reminder data source |
| **DateTime Processing** | Reminder scheduling logic |
| **Email Automation** | Automated notifications |
| **Conditional Logic** | Business-rule evaluation |
| **Loops** | Record-by-record processing |

---

## 📊 Input Data

The reminder dataset contains:

| Field | Description |
|---|---|
| `ID` | Unique reminder identifier |
| `Timestamp` | Scheduled reminder date and time |
| `Name` | Recipient name |
| `Email` | Recipient email address |
| `Message` | Reminder message |
| `Reminder Status` | Current reminder state |

### Example

```text
R001 | 2026-08-20 10:00:00 | Rahul Sharma | example@email.com | Submit the project report | Pending
```

---

## 🧠 Core Automation Logic

For each reminder record:

```text
IF status == "Pending"
    AND reminder_time <= current_time

        ↓

    Send Email

        ↓

    Update Status → "Sent"

ELSE

    Skip Record
```

This allows the same dataset to be processed repeatedly without sending reminders that have already been marked as sent.

---

## 📁 Repository Structure

```text
smart-reminder-email-automation/
│
├── README.md
│
├── data/
│   └── sample-reminders.xlsx
│
├── docs/
│   ├── screenshots/
│   │   ├── input-data.png
│   │   ├── bot-workflow.png
│   │   ├── execution.png
│   │   └── status-updated.png
│   │
│   └── workflow-v1.png
│
└── CHANGELOG.md
```

> Automation Anywhere Community Edition may restrict bot export capabilities. Therefore, the repository focuses on documenting the implementation, workflow, test data, screenshots, and project evolution.

---

## 🧪 Testing

The V1 workflow was tested against multiple reminder records containing different timestamps and reminder states.

### Test scenarios

| Scenario | Expected Result |
|---|---|
| Pending + due timestamp | Send email |
| Pending + future timestamp | Skip |
| Already Sent | Skip |
| Multiple pending records | Process each record |
| Multiple records in one execution | Process sequentially |

---

## Future — Intelligent Automation

Potential future extension:

```text
Natural Language Request
          ↓
         AI
          ↓
Structured Reminder
          ↓
Validation
          ↓
Automation Anywhere
          ↓
Scheduled Email
```

---

## 📸 Project Evidence

Screenshots and workflow evidence are available under:

```text
docs/screenshots/
```

These demonstrate the input data, Automation Anywhere workflow, execution, and resulting status updates.

---

## 🔐 Security

This repository contains only sample/test data.

No real credentials, passwords, API keys, or private user information should be committed to the repository.

---

## 📄 License

This project is licensed under the **MIT License**.

See the [`LICENSE`](LICENSE) file for details.

---

## 👨‍💻 Project Status

This project is being developed incrementally to demonstrate the evolution from a basic RPA workflow into a more reliable, production-style automation system.