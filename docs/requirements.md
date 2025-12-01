# Specification - Requirements: RnD Evidence Capture & CRM Portal
**Project:** PGR Advisory "RnD Evidence Capture & CRM Portal"
**Vendor:** IntrinsicAi

---

## 1. Introduction & Definitions
This document serves as the definitive statement of requirements. It forms the basis for the solution's cloud architecture, data management strategy, and application logic.

### Requirement Categories
* **Universal:** Overarching requirements applying to the entire solution.
* **Core:** Foundational requirements for the Minimal Viable Product (MVP) to onboard initial clients.
* **Extension:** Feature requirements that can be "bolted on" as standalone components.

---

## 2. Universal Application Requirements

### UI & UX
* **Brand:** The application must adhere to the PGR Advisory brand guidelines.
* **Responsiveness:** Must be responsive to mobile and desktop screens.
* **PWA:** Must be developed as a Progressive Web Application (PWA) installable on mobile devices.
* **Performance:** Must have minimal wait times for users.
* **Navigation:** Common convenience functions (return to home, logout, etc.) must be provided.
* **Browser Support:** Fully functional across Chrome, Edge, Safari, and Firefox without plugins.

### Security
* **Encryption:** Data must be encrypted in transit (HTTPS) and at rest (Database).
* **Scanning:** All file uploads must undergo automated virus/malware scanning upon ingestion.

### Deployment & Hosting
* **Hosting:** Solution must be hosted on a PGR Advisory Azure tenancy.

### Authentication & Access
* **SSO:** Authentication handled via Single Sign-On (SSO) utilizing Microsoft Entra ID (formerly Azure AD).
* **MFA:** Support Multi-Factor Authentication (MFA) enforcement where dictated by client policy.
* **Tenant Isolation:** Strict isolation based on authenticated user's email domain. A Client User must be restricted from accessing data/projects of different client entities.

---

## 3. Permissions & Roles

### PGR Advisory (Internal)
* **PGR Admin:**
    * Global oversight and control over platform configuration.
    * **Global Client Management:** Onboard, revoke, and offboard clients.
    * **Module Governance:** Toggle modules (e.g., Grant Scraper) for specific clients.
    * **User Admin:** Manage internal staff accounts and roles.
    * **System Config:** Manage global settings (e.g., R&D tagging categories).
* **PGR Standard:**
    * **Evidence Management:** View uploads, review, tag, and re-allocate "Unallocated Artifacts".
    * **Workflow:** Update status of specific workflows (e.g., "Data Received" to "Report Signed").
    * **Lead Gen:** Access "Patent Lead Generator" and "Grant Aggregator".
    * **Restrictions:** Read-only access to client settings; cannot delete tenants.

### Client (External)
* **Client Admin ("Master User"):**
    * **Global Visibility:** Unrestricted view of all projects/divisions within their entity.
    * **User Management:** Add staff and manage internal permissions.
    * **Unallocated Management:** Review/attribute items from the "Unallocated Artifacts" queue.
* **Client Standard:**
    * **Scope:** Operating within boundaries of specific projects/divisions.
    * **Submission:** Upload media (video, audio, docs).
    * **Tagging:** Tag uploads by Project and Category.
    * **Visibility:** strictly limited to assigned divisions/projects.

---

## 4. Data Management & Governance
* **Storage:** All data stored in a relational database to support audit/analytics.
* **Export:** Data exportable by PGR Admin for audit/redundancy.
* **Backup:** Robust backup strategy with restoration capabilities.
* **Metadata:** Evidence uploads clearly timestamped with detailed metadata.
* **Retention/Deletion:** Secure deletion method for offboarding/termination aligning with GDPR.
* **Availability:** High availability during core UK business hours (08:00 - 18:00).
* **Monitoring:** Integration with Azure-native monitoring (e.g., Application Insights).
* **Feature Flags:** Architecture must support toggling modules without code deployment.

---

## 5. Core Application Requirements

### Screen #1: Login
* **L.1:** Accessible via custom domain (e.g., portal.pgradvisory.com) over HTTPS.
* **L.2:** Unauthenticated users redirected to Microsoft Entra ID login.
* **L.3:** Role mapping based on email domain (PGR Staff -> Dashboard; Client -> Client Portal).
* **L.4:** Authenticated users without a database record redirected to "Not Authorised" page.
* **L.5:** "Maintenance Mode" redirects to branded "Service Unavailable" screen.
* **L.6:** Login denied for "Revoked" or "Archived" entities.

### Screen #2: PGR - Client Entity Management (CRM)
* **CRM.1:** Table view of Client Entities (Name, Number, Master User, Active Projects, Status).
* **CRM.2:** Pagination support (e.g., 20/50 rows).
* **CRM.3:** Searchable by key attributes.
* **CRM.4:** Filterable by key attributes.
* **CRM.5:** Create "Client Entity" modal (Name, Number, Year End Date, Sector).
* **CRM.6:** "Year End Date" triggers statutory deadline calculation (CNF +6mo, Tax Return +12mo).
* **CRM.7:** Assign "Master User" triggering invitation email.
* **CRM.8:** "Revoke Access" toggle (prevents login, retains data).
* **CRM.9:** Toggle specific modules (Grant Scraper, Patent Lead Gen) per client.

### Screen #3: PGR - CRM Workflow Command Dashboard
* **CRM.11:** Table of all active Projects (Row per workflow, e.g., R&D FY24, Patent Box).
* **CRM.12:** Filter by Service Line and Status.
* **CRM.13:** Sort by "Financial Year End" or "Deadline Date".
* **CRM.14:** Display current lifecycle status (e.g., "Data Received", "Report Signed").
* **CRM.15:** Alert/Counter for "Unallocated Artifacts".
* **CRM.16:** "Create New Engagement" modal (Client Entity, Service Line, Financial Period, Project Lead).
* **CRM.17:** Visual highlight for projects approaching statutory deadlines.
* **CRM.18:** "Quick Status Update" directly from table row.
* **CRM.19:** Click list item to access Project Detail screen.

### Screen #4: PGR Staff - Project Detail & Evidence Repository
* **ER.1:** Summary header (Client, Project Name, Year, Contact, Workflow Status).
* **ER.2:** List of evidence tagged to project (Title, Category, Date, Source, Uploader).
* **ER.3:** Pagination and Filtering by Category.
* **ER.4:** Edit metadata (Change Category, Rename, Move Project).
* **ER.5:** Drag/assign items from "Unallocated Bucket" to current project.
* **ER.6:** Bulk "Export to ZIP" maintaining folder structure by Category.
* **ER.7:** Dynamic "Workflow Status" dropdown based on Service Line.
* **ER.8:** Internal Notes (visible only to PGR staff).
* **ER.9:** Create "Pending Work" items (Tasks) appearing on Client Dashboard.

### Screen #5: Team Management
* **M.1:** Table of registered users (Name, Email, Role, Status).
* **M.2:** "Invite New User" modal.
* **M.3:** Revoke access for specific users.

### Screen #6: Client Portal - Evidence Capture & Library
* **ECL.1:** Table of uploaded evidence (Title, Date, Source, Category, Status).
* **ECL.2:** Pagination, Search, Filtering.
* **ECL.3:** Visual icons for file types (Video, Doc, Audio).
* **ECL.4:** Upload button with descriptive guidance.
* **ECL.5:** Upload modal supporting browse/drag-and-drop.
* **ECL.6:** Tag upload to Project and Category.
* **ECL.7:** Ability to leave Project blank (sends to "Unallocated Bucket").
* **ECL.8:** Capture Title and Description.
* **ECL.9:** Support Word, PDF, PPT, Image, Audio formats.
* **ECL.10:** Error handling for size limits or restricted formats.
* **ECL.11:** Status indicators (Processing, Ready, Error).
* **ECL.12:** Detail modal to download or delete files.
* **ECL.13:** Indicate "Source" (Web vs. Forwarded Email).

---

## 6. Extension Application Requirements

### Patent Lead Generator (Internal BD Tool)
* **EX.1:** Scheduled scraping engine targeting public patent databases (IPO, EPO).
* **EX.2:** Filters to isolate companies evidencing R&D activity.
* **EX.3:** AI model support to qualify leads against PGR guidelines.
* **EX.4:** Output "Lead List" accessible only to PGR staff.
* **EX.5:** Export functionality for leads.

### Grant Aggregator Engine
* **EX.6:** Ingest data from aggregated public grant feeds (not scraping provider sites).
* **EX.7:** "Matching Algorithm" comparing grants to Client Profiles (Sector, Region, Size).
* **EX.8:** Module Toggling by Admin.
* **EX.9:** Client Dashboard "Grant Opportunities" widget (if enabled).

### AI Summarisation & Transcription
* **EX.10:** Trigger LLM "Snapshot" summary for text-heavy docs/emails.
* **EX.11:** Summary visible in Evidence Detail modal.
* **EX.12:** Automatic transcription for audio files.

### Advanced Ingestion (Email & WhatsApp)
* **EX.13:** Email Alias Routing (e.g., rnd@pgradvisory.com) parsing sender domain.
* **EX.14:** Route attachments to client's "Unallocated Artifacts" if domain matches.
* **EX.15:** WhatsApp Business API integration for image/note submission.

---

## 7. Stretch Requirements

### Key Person Risk Monitor
* **EX.16:** Scheduled check against public registers (LinkedIn) to flag if a "Key Technical Person" leaves a client.

### Client Screen: Pending Work
* **PW.1:** "My Projects" list showing active engagements and status.
* **PW.2:** "Pending Work" list showing tasks assigned by PGR.
* **PW.3:** Filtered by user permissions.
* **PW.4:** Update status (e.g., "Done") or click to open Upload Modal.
* **PW.5:** Access/Edit unallocated evidence items.
* **PW.6:** Respect Permission System.
* **PW.7:** Display relevant "Deadline" or "Due Date".
* **PW.8:** Navigation cards for "Grant Scraper" if enabled.