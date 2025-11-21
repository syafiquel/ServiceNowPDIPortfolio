
# ServiceNow Portfolio \#1: Advanced Incident Management System

## 🎯 **Project Scope**

- Build a comprehensive Incident Management application using ServiceNow PDI.
- Showcase expertise in table customizations, business rules, workflow automation, REST API, integrations, dashboarding, and ServiceNow security best practices.

***

## 📋 **Key Activities**

### **1. Platform Setup**

- Registered on ServiceNow Developer Program and provisioned a Personal Developer Instance (PDI).
- Activated the ITSM plugin for incident management modules.
- Configured admin access for full customization.


### **2. Customization \& Development**

- **Custom Fields:** Added “Root Cause Analysis”, “Resolution Impact Score”, and reference fields to the `incident` table.
- **Business Rules:** Automated assignment and escalation logic with scripts to:
    - Auto-assign critical incidents.
    - Prevent incident closure without a root cause.
    - Recalculate priorities on SLA breach.
    - Calculate affected users based on CMDB data.
- **Client Scripts:** Implemented dynamic UI logic for field visibility and validation.
- **Reusable Script Include:** Created `IncidentHandler` utility class for impact/SLA calculation.


### **3. Workflow Automation**

- Designed an automated incident intake and assignment process in Flow Designer, including intelligent categorization and notification actions.
- Configured incident update validation workflow, integrating with data policies and notifications.


### **4. Email Notification Testing**

- Enabled email sending in PDI; validated workflow emails using Guerrilla Mail and Mailinator with no setup required beyond the ServiceNow email properties toggle.
- Verified sys_email logs for generated messages due to email provider limitations.


### **5. REST API Creation**

- Developed a scripted REST API (`incident_mgmt_api`) with GET and POST resources for querying and creating incidents.
- Selected “Table API” as a default ACL due to PDI restrictions, ensuring authentication is required.
- Tested endpoints using REST API Explorer and Postman with admin credentials.


### **6. Reporting/Dashboard**

- Built Incident trend and resolution reporting.
- Configured dashboards displaying open incidents, MTTR, SLA, and assignment group performance.


### **7. Security \& ACL**

- Chose the most permissive available default ACL (e.g., “Table API”) as required by the PDI when custom ACLs could not be created.
- Documented security considerations and the limitations of PDI-admin override behavior.


### **8. Test Plan**

- Created tabular and checklist-style test cases for every rule, workflow, REST API, and dashboard component.
- Used Scripts - Background for functional testing and included log/trace statements for debugging.

### **9. Access**

- Personal Developer Instance (PDI) URL
    - [PDI URL](https://dev317847.service-now.com/login.do?user_name=admin&sys_action=sysverb_login&user_password=*!1velv1LFTC)

- Incident Management Dashboard URL
    - [Dashboard URL](https://dev317847.service-now.com/now/platform-analytics-workspace/dashboards/params/edit/true/tab-sys-id/71f2e8d283117a10da1b9730ceaad354/sys-id/75f2a4d283117a10da1b9730ceaad381/__state__/b64~eyI5MjNhOTEzYjUzMmMwMTEwYWFiOWRkZWVmZjdiMTI0MyI6eyJsaXN0X2NvbnRyb2xsZXJfMyI6eyJfIjp7InF1ZXJ5Ijoic3RhdGU9N15HUk9VUEJZYXNzaWdubWVudF9ncm91cCJ9fX19)

### **10. Incident Management Update Set XML file**

- Contains all resources of Incident Management Update Set exorted as a single XML file.
    - [Update Set URL](https://raw.githubusercontent.com/syafiquel/ServiceNowPDIPortfolio/refs/heads/main/incident_management_update_set.xml)

***

## 📝 **Portfolio Documentation/Best Practices**

- **All development tasks, configurations, and test evidence captured with screenshots.**
- **Described environment constraints (PDI, email, ACL) in documentation and portfolio README.**
- **Summarized end-to-end solution in architecture overviews and step-by-step build notes.**
- **Explained production migration considerations around email setup, custom ACLs, and non-admin security.**
- **Included code snippets, test logs, and REST resource documentation in submission.**

***

## 🔐 **Security Note**

> *In the PDI setting, “Table API” or similar default ACLs were used when custom REST ACL creation was not possible. All testing done with an admin user. For production deployment, recommend scoped, role-based ACLs and OAuth or key-based API authentication.*[^4][^11][^12]

***

## 📦 **Outcome**

- Demonstrated ServiceNow developer skills across customization, automation, API integration, and platform governance.
- Produced a ready-to-review technical portfolio with practical, testable artifacts and clear documentation.

---
<span style="display:none">[^1][^10][^2][^3][^5][^6][^7][^8][^9]</span>

<div align="center">⁂</div>

[^1]: https://www.servicenow.com/docs/bundle/zurich-api-reference/page/build/applications/concept/api-rest.html

[^2]: https://www.servicenow.com/docs/bundle/zurich-api-reference/page/integrate/inbound-rest/concept/ppm-api.html

[^3]: https://www.servicenow.com/docs/bundle/zurich-api-reference/page/integrate/inbound-rest/concept/c_RESTAPI.html

[^4]: https://www.rapdev.io/blog/crafting-good-apis-in-servicenow

[^5]: https://vexpose.blog/2022/10/28/servicenow-cmdb-rest-api-tutorial/

[^6]: https://www.redhat.com/en/blog/ansible-and-servicenow-part-3-making-outbound-restful-api-calls-red-hat-ansible-tower

[^7]: https://www.scribd.com/document/258794946/Using-ServiceNow-SOAP-and-REST-APIs-With-Demo-Sandbox-Environment

[^8]: https://www.servicenow.com/docs/bundle/zurich-api-reference/page/integrate/custom-web-services/concept/c_ScriptedRESTAPIExamples.html

[^9]: https://www.servicenow.com/docs/bundle/zurich-application-development/page/build/app-engine-studio/concept/template-library.html

[^10]: https://www.servicenow.com/docs/bundle/zurich-it-business-management/page/product/project-management/task/t_CreateAPortfolio.html

[^11]: https://support.servicenow.com/kb?id=kb_article_view\&sysparm_article=KB0813159

[^12]: https://www.servicenow.com/docs/bundle/xanadu-api-reference/page/integrate/custom-web-services/task/t_WbSvcRqACL.html

