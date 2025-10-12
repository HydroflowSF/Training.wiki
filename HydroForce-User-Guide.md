# HydroForce User Guide

## Overview
HydroForce is an offline-capable field service companion for scheduling site visits, completing service jobs, managing chemical logistics, and syncing results back to Salesforce. This guide summarizes the current features and how to use them in the mobile app.

## Download
You cannot search for the app in the Play/App stores, so use these links
[iOS Version](https://apps.apple.com/app/id6670230564) | [Android Version](https://hydroflowiius-my.sharepoint.com/:f:/g/personal/cswart_hydroflow_com_au/EqOewVISlH9IpMtqCo-Rh1UBPM_nbKkp3u96kcyH4rafFg?e=B2xTFW) | [Changelog](https://github.com/HydroflowSF/Training/wiki/HydroForce-Changelog)
>[!NOTE] 
>Android users: It will ask you permission to install from Unknown Sources. You will have to grant this permission.

## Getting Started
- **Sign in:** Use the Salesforce login prompt the first time you open the app or via **Menu → Log In**. If you lose your session, choose **Force Token Refresh** or log back in.
- **Update the app:** Tap **Menu → Check for Updates** to pull over-the-air updates when you have connectivity.
- **Sync data:** Use the refresh button on the Get Visits list or **Menu → Hard Refresh** (clears local cache but keeps tokens) to download a fresh schedule.

## Main Navigation
- **Hamburger menu:** Provides shortcuts to core tools including Get Visits, Schedule, Asset Checks, IBC Manager, Completed Visits, Create Visit, Offline Mode, Theming, error reporting, and advanced sync controls.
- **Theme toggle:** Switch between light, dark, or system appearance under **Menu → Theme Mode**.
- **Offline mode:** Enable **Menu → Go Offline** to prevent network calls. Disable it when back online to sync.

## Site Visits & Scheduling
### Get Visits (Home)
- Lists all site visits grouped by planned/completed status for the selected date.
- Use the date pill to open the date picker. The app caches your selection.
- Tap a site to open its available service types and job actions.

### Schedule (Up Next)
- Provides a calendar-style view with segmented filters (last month, this week, next week, sampling only, etc.).
- Shows service types per site and allows account managers to edit planned visits when online via the **Admin** button.

### Create Visit
- Launches a guided flow to create a new site visit record when you need to add work that is not yet scheduled.

### Completed Visits
- Browse recently finished visits and review service details and reports once submissions are synced.

## Working a Site Visit
### Service Type Selection
- After choosing a site, pick a service type tile (e.g., Cooling Tower Service, Boiler Service, Sampling, Field Service Report, Chemical Order, Delivery Docket).
- Each selection leads to the **Job Type** workspace where all jobs for that type are grouped in tabs.

### Job Forms
- Forms are tailored to the selected service: Cooling Tower, Boiler, Closed Loop, Filter, Disinfection, Sampling, Trade Waste, etc.
- Tabs represent individual systems/jobs. Fill required readings, checklist items, photos, and notes.
- Save progress. When ready, use the **Mark as Completed** action to mark jobs as **Completed**; the app queues uploads until connectivity returns.

### Field Service Report (FSR)
- Accessible from the service list or **Create FSR** button in Get Service Types.
- Requires connectivity today; the app alerts you if you are offline.
- Captures summary findings, customer sign-off, and generates the report record in Salesforce.

### Chemical Requests & Deliveries
- **Chemical Order** opens the delivery request form for new chemical drops.
- **Delivery Docket** records delivered volumes, signatures, and marks chemical lines as synced.
- Both flows currently require an active connection. Alerts guide you if offline mode is enabled.

## Asset & Container Management
- **Asset Checks:** Launch detailed checklist workflows for equipment inspections.
- **IBC Manager:** Track Intermediate Bulk Container registrations, transfers, and form submissions through dedicated IBC forms.

## Synchronization & Offline Support
- The app stores job data locally (AsyncStorage) so you can work offline.
- When back online, tap **Submit all jobs** within Get Service Types to push completions, or use **Menu → Sync Now** after disabling offline mode.
- Hard refresh clears cached jobs (except tokens) and triggers a full download. Only use it when local data is expendable.

## Error Handling & Support
- **Report Error** opens an in-app form to log issues for the support team.
- Automatic notifications surface when Salesforce connectivity fails or token refresh is required.
- If submissions fail, the app marks the job red and keeps data locally until you retry online.

## Tips for Reliable Use
- Sync before leaving coverage so the latest schedule is available offline.
- Re-open the app after an over-the-air update to ensure UI consistency.
- Keep an eye on the top-level status prompts (offline banners, login buttons) to know when actions need attention.
