# Paperless One ITSM Dashboard
## Wiki

![papone_logo](https://cloud.githubusercontent.com/assets/13622675/9974813/1e26ad12-5ec0-11e5-9199-9f4cfe3f0a54.png) | ![itsm_dash](https://cloud.githubusercontent.com/assets/13622675/9974801/d012fbd0-5ebf-11e5-9a2b-6ce6dabbd582.png)

### Supported tickets
* **Incident tickets** (Ensure format is IM followed by 8 digits)
* **Fulfillment Request tickets** (Ensure format is FR followed by 8 digits)
* **Problem Records** (Ensure format is PM followed by 8 digits)
* **Change Records** ( (Ensure format is C followed by 8 digits)

**Note that the numbering conventions come in handy for dynamically creating links to your ticket monitoring portal**

### Database schema
#### **Core tables**
* `app_desc`: contains a list of all the applications you currently support. Details like a short description about the application, single point of contact (SPOC) details, and the related configuration item for each of the applications is stored here.
* `user_master`: contains a list of registered users (identified by the client-supplied ID), with appropriate details like login mane, email address, valid flag, administrator flag, so on.

#### **Ticket tables**
* `incident_master`: contains details about incident tickets, like incident number, title, requestor, priority of request, assignment group and assignee, configuration index and service, triplet code, reported, last updated and SLA target date, and so on.
* `fulfillment_master`: contains details about FR tickets, like fulfillment number, title, requestor, current ststus, priority, assignment group, assignee, configuration item, service, and request, target, last update and actual closed date.
* `problem_master`: contains details about problems, like problem record number, title, application, problem phase, status, problem owner, urgency, impact, priority, configuration item, service, assignment group, assignee, classification, open date, target date, last update date, actual closed date and so on.
* `change_master`: contains details on changes to be implemented, like change number, title, category, status, requestor, change owner, priority, risk, impact, configuration item and service, planned start and end, actual start and end, last update date, assignment group, classification of change, downtime details, closure code, and so on.

