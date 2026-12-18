# BEYOND | بيوند

**Why stop? Go beyond.** A bilingual, mobile-first Al Dhafra discovery and community platform prototype.

This is a clean, independent rebuild informed by the supplied BEYOND source project, the earlier expanded code package, the passport visual references (overlapping real-world travel stamps, paper texture, ephemera), and official Al Dhafra / Liwa research. It does not overwrite or require the original Lovable project.

## Run locally

Requirements: Node.js 20+ and npm.

```bash
npm install
npm run dev
```

Open the local URL printed by Vite. To create a production build:

```bash
npm run build
npm run preview
```

The application runs in **local interactive demo mode** without an account, API key, AI credit or paid service. Demo state is saved in the browser's `localStorage` under `beyond-demo-v1`. Use Profile → Reset demo data on this device to reset it.

## What works in this prototype

- English / Arabic interface toggle, RTL layout and responsive mobile/desktop layout.
- Visitor home, region discovery, search, category filters, saved places and external map directions.
- Local business directory and business profiles with products / menus / experiences. Sample vendors are explicitly demo examples, not confirmed Liwa Festival vendors.
- Youth opportunity board, expression-of-interest flow, draft creation and visible safeguarding requirements. This is not a live recruitment system.
- Digital passport with irregular overlapping stamp art, locked/earned states and clickable stamp memories.
- Visitor code, staff stamp desk and duplicate-stamp protection in the local demo state. This simulates an in-person verification flow; it is not secure production QR issuance.
- Business dashboard, offerings, feedback view and admin review queue.
- Bilingual, curated guide with local rule-based responses and source links. It is not an LLM and does not invent live opening hours, ticket availability or directions.
- Persistent demo data and reset control.

## Important production boundaries

This build is an interactive prototype, not a deployed multi-user service. Local demo data is device/browser-specific and is not shared between visitors, staff, businesses or admins. A real release requires:

1. A Supabase project, reviewed migration and environment variables. Start with a staging project; do not point this at the original BEYOND database without a verified backup and migration plan.
2. Supabase Auth, verified role approvals, secure server-side stamp-token creation/redemption, rate limits and audit logging. The included `supabase/schema.sql` is a foundation and must be reviewed and tested in staging before production use.
3. A real business-verification process, trusted destination coordinates, approved vendor records, accurate menus/prices/hours and image rights.
4. Real youth programme rules, age/eligibility checks, guardian consent process where required, named adult supervisors, staff training and escalation contacts. The prototype deliberately avoids direct adult-to-minor messaging.
5. Native-speaker review of all Arabic copy, especially legal, safety, heritage and programme wording.
6. Real AI guide integration only after choosing a provider, adding server-side secrets and grounding answers in approved content. Do not expose service-role keys in browser code.
7. Accessibility, browser/device testing, security review, backup/restore testing, privacy notice, terms and a production incident process.

## Data and editorial policy

- Region facts and destination descriptions are kept separate from illustrative demo business listings and opportunities.
- No invented vendor partnership, event participation, prices, schedules, visitor numbers or availability are represented as confirmed facts.
- External directions open Google Maps search; BEYOND does not provide turn-by-turn navigation.
- Location is not continuously tracked. The prototype does not request location permission.
- Feedback is anonymous by default and the optional contact control is deliberately non-functional in demo mode.
- The guide uses a small set of curated rules and official links. It should not be described as an AI-powered live assistant until connected to a grounded backend.

## Official research links used for the initial region content

- Experience Abu Dhabi, [Al Dhafra](https://visitabudhabi.ae/en/where-to-go/regions/al-dhafra)
- Experience Abu Dhabi, [Tel Moreeb](https://visitabudhabi.ae/things-to-do/nature-and-wildlife/natural-wonders/tel-moreeb)
- Experience Abu Dhabi, [Liwa International Festival](https://visitabudhabi.ae/en/events/liwa-international-festival)
- Abu Dhabi Media Office, [Liwa International Festival 2027 announcement](https://www.mediaoffice.abudhabi/en/arts-culture/under-the-patronage-of-hamdan-bin-zayed-liwa-international-festival-2027-liwa-2027-to-take-place-in-al-dhafra-region/)
- Official Liwa Festival, [Plan your visit](https://liwainternationalfestival.ae/en/plan-your-visit)
- Abu Dhabi Government, [About Abu Dhabi](https://www.abudhabi.gov.ae/en/about-abu-dhabi/)

Festival dates and schedules are time-sensitive. Confirm them against official channels before displaying them as current.

## Project structure

```text
src/
  App.tsx       Main role-aware interactive application and workflows
  data.ts       Typed editorial content and explicitly illustrative demo data
  main.tsx      React entry point
  styles.css    Responsive visual system and RTL support
supabase/
  schema.sql    Auth, roles, destinations, businesses, offerings, stamps,
                opportunities, feedback, audit tables and starter RLS policies
```

## Visual direction

Desert sand, heritage burgundy, palm green, muted gold and warm paper. The passport deliberately uses imperfect ink stamps with different shapes, angles and overlapping placement rather than a uniform dashboard grid. The original uploaded reference photos were used as design guidance only; no personal photos are embedded in this package.
