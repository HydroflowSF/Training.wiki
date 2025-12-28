# Service Agreement Proposal Generator - User Guide

This guide explains how to use the Service Agreement Proposal Generator to create, manage, and send service proposals to customers.

## Accessing the Proposal Generator

1. Navigate to an **Account** record in Salesforce
2. Click on the **Service Agreement** tab
3. The Proposal Generator will load automatically

---

## Overview

The Proposal Generator walks you through a 6-step wizard to create customized service proposals:

| Step | Name | Purpose |
|------|------|---------|
| 0 | Initial Selection | Choose proposal type and manage existing proposals |
| 1 | Services | Select services, chemicals, and lab tests |
| 2 | Pricing | Review pricing breakdown and request discounts |
| 3 | Terms | Set contract duration and accept terms |
| 4 | Email | Customize the customer email |
| 5 | Review | Final review and generate proposal |

---

## Step 0: Initial Selection

### Creating a New Proposal

1. Select a **Proposal Type**:
   - **General** - Standard service proposals
   - **Corporate** - Corporate account proposals
   - **Engineering** - Engineering-focused proposals
   - **Quick** - Simplified quick proposals

2. Click **Create New Proposal** to begin

### Managing Existing Proposals

The table displays all proposals for this account with:

| Column | Description |
|--------|-------------|
| Date | When the proposal was created |
| Type | General, Corporate, Engineering, or Quick |
| Status | Draft, Sent, Viewed, Signed, Expired, or Cancelled |
| Discount | Pending, Approved, Auto-Approved, or Denied |
| Start Date | Service commencement date |
| Duration | Contract length in years |
| Price | Total proposal value |

**Available Actions:**
- Click a **Draft** proposal to continue editing
- Click **Cancel** to cancel a draft proposal
- Click any proposal row to view details

---

## Step 1: Services Selection

This step is organized by **System Type** tabs:

- Cooling Towers
- Boilers & Closed Loops
- Treated Water
- Trade Waste
- Other
- Admin

### Selecting Services

1. Click on a system type tab to view available services
2. **Toggle the checkbox** next to each service you want to include
3. Adjust **Time per service** (minutes) if needed

> **Note:** Service Duration is prefilled based on standard times, but it is **highly recommended** to review and adapt these to match specific customer requirements.

### Selecting Chemicals

1. Scroll to the **Chemicals** section within each system type
2. **Toggle the checkbox** to select chemicals
3. Adjust the **Quantity** as needed

> **Important:** Chemical quantities are **prefilled based on Delivery Requests**. Please review these quantities carefully and adjust if necessary.

Chemicals are categorized as:
- **Included Chemicals** - Included in the invoice price (non-billable)
- **Expected Sales** - Billable items marked up for revenue

### Selecting Lab Tests

When a sampling service is selected:
1. A **Lab** dropdown appears
2. Select the appropriate laboratory
3. Lab test pricing is calculated automatically based on water source

> **Action Required:** If you notice **missing lab tests** that should be available, please notify the Salesforce Admin.

### Adding New Services or Chemicals

> **Important:** New services and chemicals **cannot be added** directly by users. Please contact the **Salesforce Admin** to request additions.

---

## Step 2: Pricing Verification

Review the complete pricing breakdown before proceeding.

### Pricing Table

| Column | Description |
|--------|-------------|
| System Type | The system category |
| Contract Hours | Total hours allocated |
| Service Price | Cost of selected services |
| Lab Testing | Cost of laboratory tests |
| Included Chemicals | Non-billable chemical costs |
| Expected Sales | Billable chemical revenue |
| Subtotal | Total per system type |

### Summary Cards

- **Invoice Price** = Services + Lab Testing + Included Chemicals (amount charged to customer)
- **Expected Sales** = Billable Chemicals (additional revenue opportunity)

### Requesting a Discount

1. Click the **Request Discount** button
2. In the discount modal:
   - Adjust **Service Price** discount (0-50%)
   - Adjust **Included Chemicals** discount (0-50%)
   - Adjust **Billable Chemicals** discount (0-50%) or set individual item discounts
3. Enter a **Justification** explaining the reason for the discount
4. Click **Submit Request**

**Discount Approval Process:**
- Small discounts may be **auto-approved** immediately
- Larger discounts require **pending approval**
- Discount requests are sent to **Peter Pachacz** for review
- You will be notified when the discount is approved or denied

---

## Step 3: Terms & Conditions

### Setting Contract Terms

1. **Service Start Date** - Select when services will begin
2. **Service Duration** - Choose contract length:
   - 1 Year
   - 2 Years
   - 3 Years
   - 4 Years
   - 5 Years

> **Note:** Service Duration is prefilled, but it is **highly recommended** to adapt this to match the customer's specific requirements.

3. **Terms Confirmation** - Check the box to confirm you have reviewed and accept the Terms & Conditions

> You must confirm the Terms & Conditions to proceed to the next step.

---

## Step 4: Email Customization

Prepare the email that will be sent to the customer with the proposal.

### Editable Fields

| Field | Description |
|-------|-------------|
| To | Customer email address |
| Subject | Email subject line |
| Body | Email message content |

### Using Merge Fields

Click any merge field button to insert dynamic content:

- `{{AccountName}}` - Customer's account name
- `{{ContactName}}` - Contact person's name
- `{{ProposalNumber}}` - Proposal reference number
- `{{ServiceStartDate}}` - Start date of services
- `{{ServiceDuration}}` - Contract duration
- `{{TotalPrice}}` - Total proposal value

Merge fields are automatically replaced with actual values when the email is sent.

---

## Step 5: Final Review & Generate

### Review Summary

**Left Panel - Pricing:**
- Annual Invoice Price (prominently displayed)
- Service cost breakdown
- Lab testing costs
- Included chemicals
- Expected Sales total

**Right Panel - Details:**
- Proposal Type
- Account Name
- Contract Hours
- Number of Systems
- Number of Services
- Number of Chemicals

### Generating the Proposal

1. Review all details carefully
2. Click **Generate Proposal**
3. Wait for the PDF to be created (loading spinner will display)
4. Once complete, two buttons appear:
   - **Preview PDF** - Opens the proposal PDF in a new tab
   - **Send Email** - Sends the proposal to the customer

### After Generation

- Download the PDF for your records
- Send the email to the customer
- The proposal status changes to **Sent**
- Customer can view, sign, or let the proposal expire

---

## Status Tracking

Track proposal progress through these statuses:

| Status | Description |
|--------|-------------|
| Draft | Proposal is being created/edited |
| Sent | Proposal has been sent to customer |
| Viewed | Customer has viewed the proposal |
| Signed | Customer has signed the proposal |
| Expired | Proposal has passed its expiration date |
| Cancelled | Proposal was cancelled |

---

## Common Tasks

### Resume a Draft Proposal

1. Go to the Account's **Service Agreement** tab
2. Find the draft proposal in the table
3. Click on the proposal row
4. Continue editing from where you left off

### Cancel a Proposal

1. Go to the Account's **Service Agreement** tab
2. Find the proposal in the table
3. Click **Cancel** (only available for Draft status)
4. Confirm the cancellation

### Check Discount Status

1. Go to the Account's **Service Agreement** tab
2. View the **Discount** column in the proposals table
3. Statuses: Pending, Approved, Auto-Approved, or Denied

---

## Need Help?

### For Missing Lab Tests
Contact the **Salesforce Admin** to have lab tests added to the system.

### For New Services or Chemicals
Contact the **Salesforce Admin** to request new services or chemicals.

### For Discount Approvals
Discount requests are reviewed by **Peter Pachacz**. Contact him directly for urgent requests.

### For Technical Issues
Contact the **Salesforce Admin** for technical support.

---

## Quick Reference

| Action | Contact |
|--------|---------|
| Add new services | Salesforce Admin |
| Add new chemicals | Salesforce Admin |
| Missing lab tests | Salesforce Admin |
| Discount requests | Peter Pachacz |
| Technical issues | Salesforce Admin |
