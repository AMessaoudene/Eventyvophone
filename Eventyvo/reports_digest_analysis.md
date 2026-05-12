# Reports & Digests — Audit & Enhancement Plan

## 1. What Exists Today (Full Inventory)

### 1.1 PDF Report Services (`src/report/report.service.ts`)

| Method | Trigger | Audience | Pages |
|---|---|---|---|
| `generateSubmissionsReport` | On-demand (GraphQL) + hourly cron | Organiser | 1 |
| `generateRevenueReport` | On-demand (GraphQL) + hourly cron | Organiser | 1 |
| `generateAttendanceReport` | On-demand (GraphQL) + hourly cron | Organiser | 1 |
| `generateFullEventReport` | Hourly cron + post-event cron | Organiser | 3–N |
| `generateBillingReport` | On-demand | Admin | 1 |
| `generateCompanyStatsReportPdf` | Weekly cron + dev digest | Company Owner / Admin | 1 |
| `generateDailyAdminReportPdf` | Daily 08:00 cron | Internal Admin | 1 |

### 1.2 Digest / Email Services

| Service | File | Schedule | Audience | Channel |
|---|---|---|---|---|
| `DailyAdminReportService` | `report/daily-admin-report.service.ts` | Daily 08:00 | Internal admin | Email + PDF |
| `EventReportSchedulerService` | `report/event-report-scheduler.service.ts` | Every hour | Event organiser | Email + 4 PDFs |
| `CompanyReportExportCronService` | `report/company-report-export-cron.service.ts` | Monday 09:00 | Company owner | Email + PDF |
| `UserDigestService` | `notification/services/user-digest.service.ts` | Daily 08:00 & Monday 09:00 | Organiser (company owner) | Email (inline HTML) |
| `AutomationWeeklyDigestService` | `event/services/automation-weekly-digest.service.ts` | Monday 07:00 | Company owner | Email + Webhook |
| `UnifiedReportingService` (ROI) | `event/services/unified-reporting.service.ts` | Every weekend | Sponsors | Email (inline HTML) |
| `DeveloperDigestCronService` | `app/developer-digest-cron.service.ts` | Daily 07:00 | Internal dev | Email + PDF |
| `InactivityDigestService` | `email-marketing/inactivity-digest.service.ts` | Monday 11:00 | Inactive end-users | Email |
| `EventAnalyticsService` | `event/services/event-analytics.service.ts` | Daily 10:00 | Organiser | Email + PDF |
| `EventBriefingService` | `event/services/event-briefing.service.ts` | Daily 09:00 | Speakers / Sponsors | Email |
| `PlatformAdminCronService` | `platform-admin/platform-admin-cron.service.ts` | Daily 07:00 | Ops team | Logger only |

---

## 2. Current Problems — What Is Wrong

### 🔴 Critical Issues

#### 2.1 PDF Reports Are Unstyled Text Dumps
All PDFs use bare `PDFDocument` with no colours, no tables, no logo, no header/footer, no page numbers, and no visual hierarchy. The output is indistinguishable from a plain-text log file. Every section is just underlined text followed by `doc.text()` lines.

```
// Current approach (all reports look like this):
doc.fontSize(16).text('3. Revenue Summary', { underline: true });
doc.moveDown();
doc.fontSize(12).text(`Total payments: ${payments.length}`);
doc.text(`Total revenue (COMPLETED): ${totalRevenue} DZD`);
```

#### 2.2 Funnel Drop-Off Has a Hardcoded Zero for Views
In `report.service.ts` line 422, `views: 0` is permanently hardcoded. The `TrackingAnalyticsService` already exists and is used by `UnifiedReportingService`, but it is never called in the funnel calculation.

```typescript
return {
  views: 0,       // ← BUG: hardcoded, TrackingAnalyticsService exists and is usable
  registrations,
  paid: paidCount,
  attended,
};
```

#### 2.3 Duplicate Post-Event Email Triggers
Both `EventAnalyticsService` (daily at 10:00) and `EventReportSchedulerService` (every hour) independently query for recently-ended events and email the organiser. If an event ends at e.g. 21:00, the organiser can receive two separate report email threads within 13 hours.

#### 2.4 Platform Health Report Is Never Sent
`PlatformAdminCronService.platformHealthReportJob()` calls `this.logger.log(JSON.stringify({...}))` — the data is calculated but only written to logs. No email, no webhook, no dashboard push. The operator never sees it unless they tail logs.

#### 2.5 Developer Digest Is Gated on Failures Only
`DeveloperDigestCronService` skips sending if `failedWebhooks === 0`. This means on healthy days, the dev team receives no signal at all — no confirmation the system is healthy, no baseline metrics to compare against later.

---

### 🟠 Major Gaps — Missing Data

#### 2.6 No Trend / Comparison in Digests
`UserDigestService` shows absolute numbers (e.g. "47 Registrations") with no indication of whether that's better or worse than the previous period. The digest is not actionable without context.

#### 2.7 No Per-Event Breakdown in Organiser Digest
The organiser digest aggregates across ALL their company's events. If a company runs 5 events, they see one combined revenue number with no way to know which event drove it.

#### 2.8 Rich Data Sources Are Never Used in Reports
These services exist in the codebase but are **never called** in any PDF or digest:

| Available Service / Entity | What It Provides | Currently Used in Reports? |
|---|---|---|
| `EventKPIService.getEventGoalsSummary` | KPI progress, OKR completion %, MoS achieved | ❌ No |
| `ROIReportService.generateExhibitorROI` | Lead quality, stand traffic, dwell time | ❌ No |
| `SurveyService` (survey-cron.service.ts) | Post-event satisfaction scores | ❌ No |
| `TrackingAnalyticsService` | Page views, unique visitors, referral sources | ❌ No (funnel hardcoded to 0) |
| `FinanceService.getTransactionSummary` | Income vs expense net P&L | ❌ No |
| `EventKPIService` (ticket type) | Breakdown by offer/ticket type | ❌ No |
| `B2BLabAppointment` (beyond counts) | Appointment quality, industry breakdown | ❌ No |
| `LeadScore` entities | Lead quality tiers (hot/warm/cold) | ❌ No |

#### 2.9 Company Weekly Report Only Has 3 Stats
`CompanyReportExportCronService` sends:
- Events Active
- Total Registrations (all time, not period-filtered)
- Revenue (all time, not period-filtered)

Missing from company report:
- Revenue this week vs last week (MoM / WoW trend)
- Top event by registrations
- Top event by revenue
- Upcoming events (next 7 days)
- Pending submissions count (requires action)
- Refund / cancellation count

#### 2.10 Sponsor ROI Digest Contains Hardcoded Zeroes
In `unified-reporting.service.ts` line 136:
```html
<li>B2B Networking Matches Activated: 0</li>
```
B2B appointment data is available in the DB (`B2BLabAppointment`) but is never queried for the sponsor digest.

---

### 🟡 Readability & UX Issues

#### 2.11 All Digest Emails Use Raw Inline HTML Strings
`UserDigestService`, `UnifiedReportingService`, and `EventReportSchedulerService` build entire HTML emails as template literal strings inside the service file. This means:
- No shared branding/header/footer
- Inconsistent styling (some use `#007bff`, some use `#4b2d83`)
- No responsive design (mobile email rendering will break the flex layout)
- Impossible to preview or update templates without touching service logic

#### 2.12 No Visual Hierarchy in Digest Emails
The `UserDigestService` email has 3 stat boxes but:
- No trend arrow (↑↓) or percentage change
- No colour coding (green for good, red for bad)
- No CTA per stat (e.g. "Review pending submissions →")
- No event-level detail table

#### 2.13 PDF Has No Cover Page Branding
No logo, no Eventyvo brand colours, no company logo, no event banner image.

#### 2.14 PDF Has No Table-of-Contents Page
The full event report can span 6+ pages with no TOC or page numbers, making it hard to navigate as a printed document.

---

### 🟡 Architectural Issues

#### 2.15 No Digest Preference Respect
`UserDigestService` sends to all company owners regardless of notification preferences. The `NotificationPreference` entity already exists with opt-in/opt-out flags, but is never consulted.

#### 2.16 No On-Demand Full Report Query
`generateFullEventReport` can only be triggered by cron. There is no GraphQL query for it (only submissions, revenue, and attendance have resolvers). Organisers cannot download the consolidated report on demand.

#### 2.17 No CSV/Excel Export
All reports are PDF-only. Business owners frequently need tabular data (attendee lists, payment ledgers) in spreadsheet format for their own accounting tools. No CSV export exists.

#### 2.18 No Caching on Report Generation
Each report re-runs all DB queries from scratch even if nothing has changed. For large events (1000+ submissions) this is expensive and slow.

---

## 3. Enhancement Plan — Prioritised

### Priority 1 — Fix Critical Bugs (no new features, just correctness)

#### P1-A: Fix Funnel Views Hardcoded Zero
**File:** `src/report/report.service.ts`  
**Change:** Inject `TrackingAnalyticsService` and call `getTrackingPixelStats(eventId)` to populate `views` in `getFunnelDropOff()`.

#### P1-B: Eliminate Duplicate Post-Event Report Emails
**Decision:** Create a dedicated `report_delivery_log` table for full auditability.
**Change:** 
- Add `ReportDeliveryLog` entity/table.
- Before sending any report, check if a successful delivery of that type for that event/period exists.
- This prevents race conditions between the hourly scheduler and the daily analytics cron.

#### P1-C: Fix Sponsor Digest Hardcoded B2B Zero
**File:** `src/event/services/unified-reporting.service.ts`  
**Change:** Query `B2BLabAppointment` for the event and include actual appointment count, completion rate, and top exhibitors by lead count.

---

### Priority 2 — Enrich PDF Content (data is already in the DB)

#### P2-A: Add KPI & OKR Summary to Full Event Report
**File:** `src/report/report.service.ts` → `generateFullEventReport()`  
**New section 8:** Call `EventKPIService.getEventGoalsSummary(eventId)` and render:
```
Section 8: Goals & KPI Summary
  ● KPIs on track: 3/5 (60%)
  ● OKR Key Results achieved: 4/7 (57%)
  ● Measures of Success achieved: 2/3
```

#### P2-B: Wire Actual Page Views Into Funnel Report Section
Call `TrackingAnalyticsService.getTrackingPixelStats(eventId)` and add a **Section: Conversion Funnel** showing:
```
  Unique Visitors → Registrations → Paid → Attended
  1,240 → 187 (15%) → 112 (60%) → 98 (88%)
```

#### P2-C: Add Survey/NPS Score to Post-Event Report
If survey results exist for the event, include average rating and NPS breakdown in the full event report.

#### P2-D: Add Financial P&L to Revenue Report
Call `FinanceService.getTransactionSummary(eventId)` to include:
- Total income (ticket sales)
- Total expenses (logistics, catering entries)
- Net margin
- Revenue by payment method

#### P2-E: Add Lead Quality Breakdown to Exhibitor/ROI Report
The `ROIReportService` data (leads, high-intent, stand traffic, dwell time) should be embedded in the Full Event Report under a new section for events with exhibitors enabled.

---

### Priority 3 — Redesign PDF Layout (visual quality)

#### P3-A: Puppeteer-based PDF Generation
**Decision:** Switch from PDFKit to `puppeteer` to render HTML templates. This allows for rich CSS-based styling, charts, and complex layouts.
**Change:**
- Add `puppeteer` as a dependency.
- Create `src/report/pdf-generator.service.ts` that takes an HTML string and returns a PDF Buffer.
- Create HTML/CSS templates for each report type (Cover, Summary, Data Tables).
- Integrate a charting library (e.g., Chart.js or D3) that can be rendered in the browser before PDF capture.

#### P3-B: Shared Layout Components (HTML/CSS)
- `BaseReportLayout`: Purple gradient header, Eventyvo branding, footer with page numbers.
- `StatGrid`: Responsive flexbox grid for KPI tiles.
- `DataTable`: Styled tables with alternating row colors and clear headers.

Expected visual transformation:
- Cover page: brand header + event name + report type badge + generation date
- Summary page: 4–6 stat boxes in a 2×3 grid (like a dashboard)
- Data pages: proper tables with column headers, row borders, alternating shading
- Footer on every page: page X / N, report type, Eventyvo watermark

---

### Priority 4 — Redesign Digest Email Content

#### P4-A: Responsive TS String Templates
**Decision:** Keep the current TypeScript string builder approach for consistency with other emails, but adopt MJML-patterns to ensure all templates are responsive and cross-client safe.
**Change:**
- Create `src/email/templates/digest-base.template.ts` using MJML-equivalent HTML/CSS patterns.
- Ensure all email templates use a standard container, brand colors, and responsive stat cards.
- Responsive single-column layout (max-width 600px)
- Eventyvo brand header (purple gradient, logo text)
- Stat card grid with delta indicators (↑ +12% vs last week in green, ↓ -5% in red)
- Optional data table sections
- Prominent CTA buttons
- Unsubscribe/preferences link at footer

#### P4-B: Enrich `UserDigestService` Content

**Add per-period comparison:**  
Store previous period totals and compute delta. Display:
```
📈 Registrations    47  ↑ +8 vs last week
💰 Revenue     12,400 DZD  ↑ +2,100 DZD
💬 Comments     3  ↓ -1
```

**Add per-event breakdown table:**
```
Event Name           Registrations   Revenue
Summer Tech Expo          32         8,400 DZD
Startup Pitch Night       15         4,000 DZD
```

**Add action items section:**
```
⚠️  Actions Required
  • 7 submissions pending approval (Summer Tech Expo)
  • 1 event ends in 2 days (Startup Pitch Night)
```

**Add upcoming events section:**
```
📅  Your Upcoming Events (Next 7 Days)
  • Startup Pitch Night — May 16, 2026 — Algiers
```

#### P4-C: Enrich `DeveloperDigestCronService` Content

Always send (not just on failures). Include:
- Failed webhooks (24h) with severity colour
- Slow GraphQL queries (if APM available)
- Cron job run status (did each scheduled job fire?) — read from a `CronLog` table if exists
- Subscription distribution (how many companies on each plan)
- DB row counts for key tables (events, submissions, payments)
- Health status badge: 🟢 Healthy / 🟡 Warning / 🔴 Critical

#### P4-D: Enrich `AutomationWeeklyDigestService`

Current email only sends 4 stat rows. Enhance to include:
- Per-event automation table: which jobs are blocked, which are allowed, and **why** (the `reason` field already exists in job rows)
- Recommended action: "Upgrade to Pro to unlock Dynamic Pricing"
- Clear green/red status per automation job

#### P4-E: Enrich Company Weekly Report

Expand from 3 stats to:
- Revenue this week vs last week (with trend)
- Top 3 events by registrations (table)
- Top event by revenue
- Upcoming events count (next 7 days)
- Pending submission approvals count (requires action highlight)
- Total check-in rate across active events

---

### Priority 5 — New Capabilities

#### P5-A: Add `generateFullEventReport` GraphQL Query
**File:** `src/report/report.resolver.ts`  
Add:
```graphql
query generateFullEventReport(eventId: String!): String  # base64 PDF
```
Gate with `JwtAuthGuard` + company ownership check.

#### P5-B: Add CSV & Excel Export
**Decision:** Produce both `.csv` (lightweight) and `.xlsx` (formatted) formats.
**Change:**
- Add `exceljs` as a dependency.
- Create `src/report/tabular-export.service.ts` with methods for both formats.
- Add corresponding GraphQL queries in `report.resolver.ts` returning base64.

#### P5-C: Respect Notification Preferences in Digests
**File:** `src/notification/services/user-digest.service.ts`  
Before sending, query `NotificationPreference` for the user and skip if `digestFrequency` is `NONE` or the period doesn't match their preference.

#### P5-D: Report Delivery Tracking
Add a `report_delivery_log` table (or use `AuditLog`):
```
eventId, type (FULL|REVENUE|ATTENDANCE), sentAt, recipientEmail, status
```
Use this to:
- Prevent duplicate sends (P1-B fix)
- Display "Last report sent: 3 days ago" on the dashboard
- Allow organiser to request re-send via GraphQL mutation

#### P5-E: In-App Report Panel (Organiser & Admin)
**Decision:** Implement the Reports tab in both `eventyvo-front` (organiser) and `eventyvo-admin` (cross-company).
**Change:**
- **Front:** Event-specific reports for organisers.
- **Admin:** Cross-company reporting and platform-wide health monitoring.
- Features: Download buttons, live funnel visualization, KPI progress bars.

---

## 4. File-Level Change Map

### Backend (`fennec-back`)

| File | Change Type | Priority |
|---|---|---|
| `src/report/report.service.ts` | MODIFY — fix views=0, add KPI/OKR/Funnel/P&L sections, inject TrackingAnalyticsService | P1-A, P2-A–E |
| `src/report/pdf-layout.helper.ts` | **NEW** — shared PDF helper functions | P3-A |
| `src/report/report.service.ts` | MODIFY — apply pdf-layout helpers to all methods | P3-B |
| `src/report/report.resolver.ts` | MODIFY — add `generateFullEventReport` and CSV queries | P5-A, P5-B |
| `src/report/tabular-export.service.ts` | **NEW** — CSV and XLSX export | P5-B |
| `src/report/event-report-scheduler.service.ts` | MODIFY — add `reportSentAt` gate to prevent duplicates | P1-B |
| `src/event/services/event-analytics.service.ts` | MODIFY — skip post-event email if already sent by scheduler | P1-B |
| `src/event/services/unified-reporting.service.ts` | MODIFY — replace B2B hardcoded 0, use template | P1-C, P4-D |
| `src/event/services/automation-weekly-digest.service.ts` | MODIFY — richer per-job table in email | P4-D |
| `src/notification/services/user-digest.service.ts` | MODIFY — add comparison, per-event table, actions, preferences | P4-B, P5-C |
| `src/app/developer-digest-cron.service.ts` | MODIFY — always send, add health metrics | P4-C |
| `src/report/company-report-export-cron.service.ts` | MODIFY — period-filtered stats, trend, top events | P4-E |
| `src/email/templates/digest-base.template.ts` | **NEW** — shared HTML email builder | P4-A |
| `src/report/report-delivery-log.entity.ts` | **NEW** — delivery tracking entity | P5-D |
| `src/report/report.module.ts` | MODIFY — register new services and entities | All |
| `src/platform-admin/platform-admin-cron.service.ts` | MODIFY — email the health report instead of only logging | P4-C |

### Frontend (`eventyvo-front` / `eventyvo-admin`)

| Area | Change | Priority |
|---|---|---|
| Event dashboard | Add Reports tab with download buttons + funnel chart | P5-E |
| Admin dashboard | Add platform digest preview panel | P4-C |

---

## 5. Decisions Taken (Resolution)

- **Q1 (Duplicate send resolution):** Use `report_delivery_log` table for auditability.
- **Q2 (PDF library upgrade):** Switch to `puppeteer` for HTML-to-PDF rendering.
- **Q3 (CSV vs Excel):** Produce both `.csv` and `.xlsx` using `exceljs`.
- **Q4 (Email Templates):** Continue using TS string builders but ensure MJML-standard responsive HTML.
- **Q5 (Scope):** Deploy Reports panel in both `eventyvo-front` and `eventyvo-admin`.
