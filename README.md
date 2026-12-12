ServiceNow Administrator Hands On Portfolio

A collection of end to end ServiceNow ITSM, Custom Application, and Data Management solutions built and tested in a ServiceNow Personal Developer Instance (PDI).

1. Employee Onboarding Request System (ITSM & Service Portal)

Goal: Automate cross-departmental new hire provisioning from employee intake through multi-team task fulfillment and SLA tracking.

Key Capabilities Built

• Service Catalog & Portal: Created the New Hire Onboarding catalog item with structured variables (Hiring Manager, New Hire Name, Start Date, Work Location, Needs Laptop?, Laptop Type).
• Catalog UI Policies: Dynamically displayed and enforced mandatory validation on Laptop Type only when Needs Laptop? is set to Yes.
• Flow Designer Orchestration: Built a catalog flow (System User context) utilizing Get Catalog Variables and Ask for Approval to route requests to the requester's manager.
• Multi-Team Task Routing: Conditionally generated Catalog Tasks (sc_task) for Hardware and Service Desk, automatically closing the parent Requested Item (sc_req_item) upon task completion.
• SLA Management: Configured a 3-Day Onboarding SLA Definition on sc_req_item with conditional start, pause (Pending), and stop triggers.

2. Software License & Access Request System (Custom Application)

Goal: Replace manual email approvals with a governed custom application featuring tiered approvals, field-level security, and live operational analytics.

Key Capabilities Built

• Custom Data Model: Architected a standalone table (u_software_license_access_request) with auto-numbering, Incident-style form sections, journal activity streams, and dependent choice lists (Software Category -> Software Name).
• UI Governance & Client Scripting: Configured UI Policies (read-only number, conditional Expiration Date for temporary access, mandatory closure notes) and an asynchronous onChange Client Script (g_form.getReference) to auto-populate user departments.
• Tiered Approval Automation: Built a Flow Designer workflow that auto-approves Free / Standard licenses while routing Paid / Enterprise requests for manager approval.
• Security (ACLs): Restricted record deletion and Approval Status write access to admin, validated via Impersonate User persona testing.
• Reporting & Dashboards: Built a Platform Analytics Dashboard (Software License Operations) tracking total request volume by category and license tier.

3. Bulk User Onboarding & Data Migration (Import Sets & Transform Maps)

Goal: Safely ingest bulk HR user records from CSV files into production tables without creating duplicate accounts.

Key Capabilities Built

• Staging & Transformation: Created a staging Import Set table (u_bulk_user_onboarding_staging) and Transform Map targeting User [sys_user].
• Duplicate Prevention (Coalesce): Enabled Coalesce on the email field map to update existing user profiles (e.g., title/department changes) during subsequent batch imports while inserting only net-new users.

Core Skills Demonstrated

• Platform Administration: Custom Tables, Form Design, Dependent Choice Lists, Update Sets
• Process Automation: Flow Designer, Service Catalog (REQ -> RITM -> SC_TASK), SLA Definitions
• UI & Scripting: UI Policies, Catalog UI Policies, onChange Client Scripts (g_form)
• Security & Data: Access Control Lists (ACLs), Role Elevation (security_admin), Import Sets, Transform Maps (Coalesce), Platform Analytics Dashboards
