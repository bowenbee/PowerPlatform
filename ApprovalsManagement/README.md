# Approvals Management Solution

## Description
This solution provides an end-to-end interface for managing internal approval requests, including generation, tracking, reminders, and reporting.

**Key capabilities:**
- Generate approval requests to internal users via a Canvas App interface
- Fetch and display all pending approval requests from the `msdyn_approvalrequests` table
- Track approver status — showing who has approved vs. who is still pending
- Trigger reminder notifications to pending approvers
- Run a scheduled flow to identify outstanding approvals and deliver a summary report to the administrator

## Technologies Used

![Canvas App](https://img.shields.io/static/v1?label=App%20Type&message=Canvas%20App&color=742774)
![Power Automate](https://img.shields.io/static/v1?label=Automation&message=Power%20Automate&color=0066FF)
![Dataverse](https://img.shields.io/static/v1?label=Data%20Source&message=Dataverse&color=008000)

## Prerequisites

![Premium License](https://img.shields.io/badge/Premium%20License-Required-orange.svg)

- Power Platform environment with a **Premium license**
- System Administrator or System Customizer security role to import solutions
- Access to the `msdyn_approvalrequests` Dataverse table

## Setup Instructions

### 1. Import the Solution
- Navigate to [make.powerapps.com](https://make.powerapps.com)
- Select the target environment
- Go to **Solutions** > **Import Solution**
- Upload the managed solution `.zip` file and follow the import wizard

### 2. Configure Environment Variables
After import, update the following environment variables:

| Variable | Description |
|---|---|
| `Approvals - Admin Email` | Email address to receive the scheduled approval summary report |

### 3. Configure Connections
Ensure the following connections are authorized:
- **Dataverse** — for reading and writing approval records 
- **Approvals** — for sending the approvals in PowerAutomate
- **Office 365 Outlook** — for sending reminder and report emails
- **Office 365 Users** — for resolving user display names and emails in the Canvas App

### 4. Enable Cloud Flows
After import, flows may be disabled by default:
- Go to **Solutions** > open the solution > **Cloud Flows**
- Turn on each flow

| Flow Name | Description |
|---|---|
| Approvals - Get Pending Approvals & Email Summary to Admin | Gets pending approvals for the past 30 days and emails a report to the administrator. |
| Approvals - Create an Approval Test | This flow triggers from the Approvals PowerApp to create an approval request for testing purposes. |
| Approvals - Fetch Pending Approval Requests | Queries the Approval Requests Dataverse table to get the pending approvals for the past x number of days. |
| Approvals - Remind Approver of Pending Approval | Fetches the approval request and emails the pending approver a reminder to approve, along with a deep link to the approval in the Power Automate Approvals Center. |
# Approvals Administration Solution

---

## 📘 Overview

This Power Platform solution gives administrators one place to manage internal approvals. Admins can create approval requests, see which requests are still pending, chase approvers who haven't responded, and get a daily summary of outstanding approvals. It's built as a **Canvas App** on top of the **Dataverse** tables that store Power Automate Approvals, with **Power Automate** cloud flows doing the work.

Everything ships in a single solution, with one environment variable and four connection references to configure. It does need a premium license because it uses the Dataverse connector.

---

## Compatibility

<!-- BADGES -->

![Premium License](https://img.shields.io/badge/Premium%20License-Required-orange.svg "Premium Power Apps license required (Microsoft Dataverse connector)")
![On-Premises Connectors](https://img.shields.io/badge/On--Premises%20Connectors-No-green.svg "Does not use on-premise connectors")
![Custom Connectors](https://img.shields.io/badge/Custom%20Connectors-No-green.svg "Does not use custom connectors")
![Data Gateway](https://img.shields.io/badge/Data%20Gateway-No-green.svg "No on-premises data gateway required")

![App Type Canvas](https://img.shields.io/static/v1?label=App%20Type&message=Canvas%20App&color=742774 "This solution uses Canvas Apps")
![Power Automate](https://img.shields.io/static/v1?label=Automation&message=Power%20Automate&color=0066FF "This solution uses Power Automate")

![DataSource Dataverse](https://img.shields.io/static/v1?label=Data%20Source&message=Dataverse&color=008000 "Reads the Power Automate Approvals tables in Dataverse")


## 🧩 Solution Components

### Power Apps

* **Approvals Management**: a Canvas App with a tablet layout (1366 × 768) that supports portrait and landscape
* Create approval requests for one or more internal users, with **Everyone must approve** or **First to respond** modes
* View pending approval requests from the last 30 days, including which approvers have responded and which haven't
* Send a reminder to a pending approver straight from the app
* Looks up user names and email addresses with Office 365 Users

### Automation

* Power Automate cloud flows that the Canvas App calls:

  * **Approvals - Create an Approval Test**: creates the approval in "everyone must approve" or "first to respond" mode and returns success or failure to the app
  * **Approvals - Fetch Pending Approval Requests**: queries the Dataverse approval request records from the last 30 days that are still awaiting a response
  * **Approvals - Remind Approver of Pending Approval**: emails the approver a reminder with a deep link to the approval in the Power Automate Approvals center
* Scheduled cloud flow:

  * **Approvals - Get Pending Approvals & Email Summary to Admin**: runs daily, collects approvals still waiting on responses, and emails the administrator an HTML summary table with a CSV attachment
* Every app-triggered flow uses a Try/Catch pattern and sends an error message back to the app when it fails

### Data Sources

* **Dataverse**: the system Approvals tables (`msdyn_flow_approval`, `msdyn_flow_approvalrequest`, `msdyn_flow_approvalresponse`). The solution adds no custom tables.
* **Office 365 Outlook**: sends the reminder and summary emails
* **Approvals**: creates the approval requests
* **Office 365 Users**: user lookup in the app

---

## 📸 Screenshots

| Create Approval | Pending Approvals | Approval Responses |
|---|---|---|
| ![Create Approval](assets/CreateApprovalScreen.png) | ![Pending Approvals](assets/PendingApprovals.png) | ![Approval Responses](assets/ApprovalResponseScreen.png) |

---

## 🔐 Licensing & Connectivity

* ⚠️ A premium Power Apps / Power Automate license is required, because the app and flows use the **Microsoft Dataverse** connector
* ✅ No on-premises data gateway needed
* ✅ No on-premises connectors used
* ✅ No custom connectors used

Every connector is a Microsoft cloud connector, so deployment is just importing the solution and mapping connections.

---

## 🚀 Deployment

1. Import the solution into the target environment (**Solutions → Import solution**). Use the managed zip for downstream environments.
2. Set the environment variable:

   | Variable | Schema name | Purpose |
   |---|---|---|
   | Approvals - Admin Email | `pwrsol_ApprovalsAdminEmail` | Email address that receives the daily pending-approvals summary (no default value; set this before turning on the flows) |

3. Create or map the connection references for **Microsoft Dataverse**, **Approvals**, **Office 365 Outlook** and **Office 365 Users**.
4. Turn on all four cloud flows (**Solutions → Approvals Administration Solution → Cloud flows**).
5. Share the **Approvals Management** app with the administrators who will use it.

---

## 🛠️ Configuration Notes

* The summary flow runs every day of the week at **17:00 UTC**. Change the recurrence trigger if a different time zone or frequency suits better.
* The connection used for the Dataverse connector needs **read access to the Approvals tables for all users**, not just the owner's own records. Otherwise the pending list and summary only show the connection owner's approvals.
* Reminder emails link to `make.powerautomate.com/environments/<env>/approvals/received/<id>`, and the environment is resolved at runtime, so nothing needs changing per environment.
* The summary email includes a CSV attachment only when there are pending approvals.

---

## 🧪 Testing

<!-- TODO: add testing notes (browsers, form factors, sample data used) -->

---

## 📌 Known Limitations

* The **30-day** lookback is hard-coded, both in the `varCreatedLastXDays` variable and in the FetchXML filter of the fetch flow. Changing it means editing both flows.
* The pending-requests query returns at most **5,000** records.
* Only approvals created through Power Automate Approvals (Dataverse) are covered. Approvals from other systems aren't tracked.

---

## 📄 Related Documentation

* [Power Automate Approvals overview](https://learn.microsoft.com/power-automate/get-started-approvals)
* [Approval Request (msdyn_flow_approvalrequest) table reference](https://learn.microsoft.com/power-apps/developer/data-platform/reference/entities/msdyn_flow_approvalrequest)

---

## 👤 Maintainer

**Brendan Bowen**
Power Platform | Power Apps | Power Automate

---

## 📝 License

This project is provided as-is for internal or educational use.
