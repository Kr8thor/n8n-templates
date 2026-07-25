# n8n Templates - Marden SEO

A curated set of **9 production-ready [n8n](https://n8n.io) workflow templates** for
CRM, marketing, sales, finance, and e-commerce automation. Each template is an
importable n8n workflow JSON you can drop straight into a self-hosted or cloud
n8n instance and adapt to your stack.

Every workflow below has a **full walkthrough with screenshots, setup notes,
and the gotchas** on [mardenseo.com/n8n/templates](https://mardenseo.com/n8n/templates).
This repo holds the machine-readable JSON; the site holds the human-readable guide.

## Templates

| # | Template | Category | What it does |
|---|----------|----------|--------------|
| 1 | [Lead Capture - Form to CRM](workflows/lead-capture-form-to-crm.json) | Lead Generation | Capture leads from web forms and sync them to HubSpot or Salesforce with lead scoring and sales alerts. |
| 2 | [LinkedIn Lead Gen Sync to CRM](workflows/linkedin-lead-gen-sync-to-crm.json) | Lead Generation | Import LinkedIn Lead Gen form submissions into Salesforce, enriched with Clearbit company data, routed to SDRs. |
| 3 | [Automatic CRM Contact Enrichment](workflows/automatic-crm-contact-enrichment.json) | CRM | Enrich new HubSpot contacts with company data, job titles, and verified emails via Apollo and Hunter, tagged by status. |
| 4 | [Sales Activity Auto-Logger](workflows/sales-activity-auto-logger.json) | CRM | Auto-log emails, calls, and meetings from Gmail, Google Calendar, and Slack into Salesforce activities. |
| 5 | [Automated Email Campaign Sequences](workflows/automated-email-campaign-sequences.json) | Marketing | Multi-step email sequences triggered by behavior, with segmentation and A/B testing across Mailchimp and HubSpot. |
| 6 | [Social Media Post Scheduler](workflows/social-media-post-scheduler.json) | Marketing | Schedule posts to Twitter, LinkedIn, and Facebook from a Google Sheet with per-platform formatting and hashtag rules. |
| 7 | [AI-Powered Content Generation](workflows/ai-powered-content-generation.json) | AI & ML | Generate blog posts, social content, and emails with OpenAI in a consistent brand voice, then route drafts for review. |
| 8 | [Automated Invoice Processing](workflows/automated-invoice-processing.json) | Finance | Extract invoice data from emails with OCR, validate against POs, route for approval, and post bills to QuickBooks. |
| 9 | [Multi-Channel Order Processing](workflows/multi-channel-order-processing.json) | E-commerce | Consolidate orders from Shopify, WooCommerce, and Amazon, check inventory live, and trigger fulfillment via ShipStation. |

## How to use a template

1. Open your n8n instance (self-hosted or [n8n Cloud](https://n8n.io/cloud/)).
2. Click **Workflows** > **Import from File** (or paste the JSON into the
   canvas via the `...` menu > **Import from Clipboard**).
3. Open each node and fill in your credentials (HubSpot, Salesforce, OpenAI,
   Mailchimp, etc.). The workflow validates connections on save.
4. Hit **Active** to enable the trigger.

> Need the why behind each node? Each template has a step-by-step walkthrough
> at [mardenseo.com/n8n/templates](https://mardenseo.com/n8n/templates).

## Why these templates exist

Marden SEO is an automation-first agency that runs on n8n instead of paying
per-step SaaS pricing. These workflows are the ones we actually use, cleaned up
and generalized. If you are a one-person team or a small ops function trying to
replace Zapier/Make with something you control, this is a fast starting point.

Read the full playbook (self-hosting on a $6 VPS, cost breakdown, security) at
[mardenseo.com](https://mardenseo.com).

## Contributing

Found a bug, a missing integration, or a cleaner node setup? Open an issue or a
PR. We accept community-contributed templates that follow the same JSON shape
(exported from a real n8n instance, credentials removed).

## License

MIT. Use them, fork them, ship them. A link back to
[mardenseo.com/n8n/templates](https://mardenseo.com/n8n/templates) is
appreciated but not required.
