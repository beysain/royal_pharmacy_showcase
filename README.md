# Royal Pharmacy & Hospital Management System

An offline-first pharmacy and hospital management application built with Electron, React, TypeScript, and encrypted SQLite databases.

## Overview

Royal Pharmacy is an independently owned, ongoing software project designed to support pharmacy and hospital management operations.

The application currently operates offline. Each installation maintains its own local encrypted SQLite database, allowing the Pharmacy and Laboratory workstations to operate independently without requiring an internet connection or a shared local network.

## Current Architecture

- **Desktop framework:** Electron
- **Frontend:** React
- **Language:** TypeScript
- **Local database:** Encrypted SQLite
- **Operating model:** Independent offline installations

Each workstation stores and manages its own operational data locally.

## Application Screenshots

### Dashboard
![Royal Pharmacy Dashboard](screenshots/dashboard.png)

### Medicine & Inventory Management
![Products](screenshots/products)

### Sales & Billing
![Sales and Billing](screenshots/salescreen.png)

### Settings
![Settings](screenshots/settings)

## Implemented Modules & Features

### Pharmacy Management
- Medicine and inventory management.
- Purchasing and supplier management.
- Sales and billing.
- Stock management.
- Pharmacy expense tracking.

### Hospital Financial Management
- Hospital expense management.
- Income and expense reporting.
- Financial dashboards and analytics.

### Administration & Security
- User roles and permissions.
- Anti-theft functionality and controls.

### Sales Controls & Approval Safeguards
- Salespersons can request stock edits but cannot directly modify stock records.
- Discounts are restricted by limits configured by the administrator.
- Medicine returns exceeding the permitted purchase-price limit require administrator approval.  

### Application Architecture
- Offline-first desktop application.
- Encrypted local SQLite database.
- Independent workstation operation.

> The modules listed above represent implemented application functionality. Centralized online synchronization remains part of the planned development roadmap.

## Data Architecture & Sync Readiness

The data model includes several foundations intended to support future synchronization:

- Unique record identifiers independent of local auto-increment counters.
- Record creation and update timestamps.
- Soft deletion rather than permanent record deletion.
- Hospital identifiers in Laboratory tables.

These foundations are intended to support future data synchronization between independent installations.

## Planned Development

A future development phase is planned to introduce a central online database connecting Pharmacy and Laboratory data.

The intended system will:

- Allow each workstation to synchronize its local data with a central database.
- Provide combined hospital-level revenue and expense reporting.
- Support consolidated profit reporting.
- Reduce dependence on manually prepared daily reports.

**Important:** Online synchronization has not yet been implemented. The backend technology, central database, hosting, authentication, and synchronization rules remain undecided.

## Project Information

- **Ownership:** Independently owned
- **Status:** Ongoing development
- **Application type:** Offline-first desktop management software
- **Source code:** Maintained privately

## About the Developer

Developed by Bilal Shah, a Full-Stack Developer working on business applications, SaaS platforms, database-driven systems, and AI integrations.
