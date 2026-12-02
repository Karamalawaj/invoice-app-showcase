<div align="center">

<img src="assets/KRM-spectrum-HD.webp" alt="KRM — Software & AI Solutions" width="340">

**KRM · Software & AI Solutions**

# Cloud Invoice SaaS
### Multi-tenant invoicing & business operations platform

**The first product by KRM** · Founded & developed by Karam Alawaj · UAE · 2026

A bilingual, cloud-based business platform that brings invoicing, client accounts, collections, quotations, and financial operations into independent company workspaces — with a separate control plane for the platform owner.

`Multi-tenant SaaS` · `White-label` · `Arabic-first` · `Role-based access` · `Cloud-hosted`

</div>

---

## Product demo

<p align="center">
  <strong><a href="https://karamalawaj.github.io/invoice-demo/">▶ Watch the video</a></strong>
  <br>
  <sub>29 seconds · Arabic · Audio included</sub>
</p>

<p align="center">
  <a href="https://karamalawaj.github.io/invoice-demo/">
    <img src="assets/product-demo-preview.webp" alt="Play Cloud Invoice SaaS product demonstration — invoice creation, document branding and client accounts" width="720">
  </a>
</p>

See the invoicing workflow in action — from fast invoice creation and branded documents to financial oversight and organized client accounts.

[Download MP4](https://github.com/Karamalawaj/invoice-app-showcase/raw/refs/heads/main/assets/product-demo.mp4)

---

## Product at a glance

This project began as an internal tool built around real business workflows. After hands-on use in a UAE business-services office, it evolved into a multi-company SaaS architecture: each company has its own branded workspace, users, financial records, and data storage, while the platform owner manages onboarding, subscriptions, plans, and operational controls independently.

In the original office workflow, invoice preparation went from roughly **10 minutes to under one minute**. The current platform builds on that practical foundation with broader operations and multi-tenant controls.

> **Preview note:** The screenshots below are captured from the current application running in an isolated local demonstration environment. All company names, logos, invoices, balances, subscription amounts and accounts are fictional demonstration data, not real customers or commercial pricing.

## Product gallery

### 01 · Company management dashboard

The company administrator's workspace consolidates financial indicators, collections, operational activity, client search and invoice actions.

![Company management dashboard](assets/saas-company-dashboard.webp)

A second demonstration company shows an independent workspace with different branding and financial figures.

![Second company dashboard](assets/saas-second-company-dashboard.webp)

### 02 · Clients and account management

A structured client directory and individual account view bring invoice history, receipts, outstanding balances and statements together.

![Client directory](assets/saas-client-directory.webp)

![Client account and transaction history](assets/saas-client-account.webp)

### 03 · Invoice creation and branded documents

Create invoices with line items, payment details, discounts, configurable VAT and bilingual service descriptions. Company-specific templates bring branding to the generated documents.

![Invoice creation workspace](assets/saas-invoice-create.webp)

![Branded invoice document](assets/saas-invoice-document.webp)

### 04 · Separate platform owner portal

The owner control plane manages company provisioning, subscription status, plans, user limits and platform operations without being the company's day-to-day financial workspace.

![Platform owner portal with demonstration companies](assets/saas-owner-portal.webp)

![Company onboarding wizard](assets/saas-company-onboarding.webp)

### 05 · Mobile workspace

Separate mobile-oriented layouts support business workflows on smaller touch devices.

<p align="center">
  <img src="assets/saas-mobile-dashboard.webp" alt="Company dashboard on mobile" width="350">
</p>

---

## Product capabilities

| Company workspace | Platform management |
| --- | --- |
| Admin and employee dashboards | Independent owner control plane |
| Client records and account statements | Company onboarding and provisioning |
| Invoices, receipts and credit notes | Subscription and plan management |
| Quotations and conversion to invoices | Per-company feature and user limits |
| Payment tracking, expenses and reporting | Branding and document-template configuration |
| VAT, discounts and Excel exports | Backup, recovery and operational monitoring |
| Arabic/English document content and translation assistance | Security/audit controls and scoped management tools |

## Engineering highlights

- **Tenant isolation:** an independent SQLite database per company, with company-specific assets and tenant-aware access controls.
- **Separation of concerns:** independently operated company and owner applications, with distinct authentication boundaries.
- **Financial integrity:** decimal-based calculation logic, transaction-based document numbering, payment validation, concurrent-edit protection and reconciliation workflows.
- **Operational resilience:** company backups, encrypted platform backup workflows, database migrations, restore validation and rollback procedures.
- **Product flexibility:** industry-specific catalogs, configurable plans, branded invoice templates, and dedicated desktop/mobile interfaces.
- **AI-assisted workflows:** Arabic/English service-entry translation using a managed translation dictionary and optional AI integration.

## Architecture overview

```mermaid
flowchart LR
    Users["Company users"] --> Company["Company workspace"]
    Owner["Platform owner"] --> Control["Owner portal"]
    Company --> TenantA[("Company A data")]
    Company --> TenantB[("Company B data")]
    Company --> TenantC[("Company C data")]
    Control --> Platform[("Platform metadata")]
    Control --> Operations["Provisioning • subscriptions • operations"]
```

The diagram illustrates logical product boundaries only. Implementation details, deployment configuration and private customer data are intentionally excluded.

## Technology

**Backend:** Python · Flask  
**Data:** SQLite · per-tenant databases · transaction-based financial workflows  
**Frontend:** Jinja2 · HTML/CSS · JavaScript · Bootstrap  
**Cloud:** Linux · Gunicorn · Nginx · Oracle Cloud infrastructure  
**Supporting tools:** openpyxl · cryptography · QR document verification · Gemini integration

## Status

**Working SaaS product · Private implementation · Public portfolio showcase**

The original business workflow has been used in a real operational environment. The multi-tenant edition is being developed and validated for broader commercial deployment. This showcase demonstrates product functionality and engineering direction; it is not a claim of certified compliance, unlimited capacity, or completed independent security certification.

## Source & privacy

The full source code is maintained privately. This public repository contains only the project overview and sanitized visual demonstrations. Production configuration, passwords, API keys, actual business records, signatures, stamps and proprietary implementation are not published.

**© 2026 Karam Alawaj. All rights reserved.**
