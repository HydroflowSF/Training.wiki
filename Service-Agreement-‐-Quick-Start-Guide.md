A quick reference for creating service proposals in Salesforce.

---

## Getting Started

1. Open an **Account** record
2. Click the **Service Agreement** tab
3. Select a proposal type (General, ~~Corporate, Engineering, or Quick~~)
4. Click **Create New Proposal**

---

## The 6 Steps

### Step 0: Initial Selection
- Choose proposal type
- Or resume an existing draft

### Step 1: Services
- Fill in each system type tab (Cooling Towers, Boilers, etc.)
- Toggle chemicals and adjust quantities
- Select lab for sampling services

> **Tip:** Service duration (minutes) and chemical quantities (pails/drums) are prefilled. Review and adjust as needed.

> **Tip:** Chemical pricing works on a tiered scale. (1 - 4, 5 - 15, 16+)

### Step 2: Pricing
- Review the pricing breakdown
- Request discounts if needed (automatically sent to Peter Pachacz for approval)
- Discounts of less than 5% of the contract value will be auto approved
- Auto Approved discounts require a refresh of the page before they become active
- You will be notified once a Discount Request has been approved

### Step 3: Terms
- Set service start date
- Choose contract duration (1-5 years)
- Confirm Terms & Conditions (Change requests to the standard T's & C's has not been implemented yet, future implementation)

### Step 4: Email
- Customize recipient, subject, and body (don't change the email address, currently it will create havoc, fix coming soon)
- Use merge fields for dynamic content

### Step 5: Review
- Verify all details
- Click **Generate Proposal**
- Preview or send the PDF

---

## Key Reminders

| Item | Action |
|------|--------|
| Service Duration | Review and adapt to requirements |
| Chemical Quantities | Prefilled from Delivery Requests - verify amounts |
| New Services/Chemicals | Contact Salesforce Admin |
| Missing Lab Tests | Notify Salesforce Admin |
| Discount Requests | Sent to Peter Pachacz |

---

## Status Meanings

- **Draft** - Still editing
- **Sent** - Sent to customer
- **Viewed** - Customer opened it
- **Signed** - Customer accepted
- **Expired** - Past expiration date
- **Cancelled** - Cancelled by user

---

For detailed instructions, see the full [User Guide](Service-Agreement-Proposal-Generator-‐-User-Guide)
