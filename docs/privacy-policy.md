# Privacy Policy

**Last updated:** [DATE]

## Overview

This app syncs data from your QuickBooks Online account to your own Google BigQuery project. We do not collect, store, or process your data on our servers. All data flows directly from QuickBooks (via Intuit's API) to your Google Cloud project under your control.

## Data Collected

When you connect this app to QuickBooks Online via OAuth:

- **QuickBooks financial data** you authorize: invoices, customers, and other accounting entities
- **OAuth tokens** (client ID, refresh token) used solely to access your QuickBooks account on your behalf

This data is accessed only when you trigger a sync. We do not collect personal information beyond what is required for the sync functionality.

## How Data Is Used

- **Sync to BigQuery:** Data is transferred from your QuickBooks company to your own BigQuery dataset in your Google Cloud project
- **No resale or sharing:** We do not sell, rent, or share your data with any third party
- **Your control:** Data resides in your GCP project. You can delete it at any time

## Data Storage

All synced data is stored in your Google Cloud BigQuery instance. OAuth credentials are stored in your Google Cloud Secret Manager. We do not retain copies of your data.

## Security

Access to your QuickBooks data uses OAuth 2.0. Credentials are stored in GCP Secret Manager with appropriate access controls.

## Contact

For privacy-related questions, contact: **[your-email@example.com]**

---

*This policy may be updated. The "Last updated" date above indicates when changes were last made.*
