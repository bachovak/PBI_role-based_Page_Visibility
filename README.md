# Power BI RLS-Based Navigation — Learning Exercise

A worked example of implementing role-based page visibility 
in Power BI using Row Level Security (RLS) and conditional 
DAX measures.

## What this repo contains

- `pbi-role-based page visibility test_pbix.pbix` — sample 
  Power BI report with three departments (Finance, Operations, 
  HR), three RLS roles, and a dynamic navigation home page
  
- `PBI_Dynamic_Navigation_RLS_Guide.docx` — step-by-step 
  implementation guide covering the full setup from scratch

## What the report demonstrates

- A Home page with four navigation buttons, each wired to a 
  DAX measure that controls its destination and colour based 
  on the active RLS role
- Active buttons (role has access) appear in blue and navigate 
  correctly; inactive buttons appear greyed out and do nothing
- All destination pages are hidden from the page tab bar
- A PageAccess mapping table that drives both navigation UX 
  and data-level access control

## What the guide covers

- Full step-by-step build from blank report to working 
  navigation
- Why native button visibility does not exist in Power BI 
  and what the correct workaround is
- Static RLS setup for the exercise
- Data-level RLS using 0 = 1 filters on fact tables
- Dynamic RLS with USERPRINCIPALNAME() for enterprise 
  deployment
- Where the UserMapping table comes from in practice 
  (Azure AD, HR systems, data warehouse, IAM platforms)
- Governance considerations around who owns the security layer

## Key limitation

UI-level RLS controls navigation UX only — it is not a 
security measure on its own. It must always be combined with 
data-level RLS on fact tables and strict workspace access 
controls. The guide covers both.

## Stack

Power BI Desktop · DAX · Row Level Security
