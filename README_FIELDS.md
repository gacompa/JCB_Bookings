# JCB! Fields

### What Are Fields?
Fields are the **foundation** of every Joomla Component Builder (JCB) project.

They define how data is **stored**, **validated**, **rendered**, and **interacted with** in your Joomla extensions.

Fields let you control everything from the **underlying database schema** to the **user interface**, all within a single configuration.

Each Field:
- Defines **database structure** (type, size, default, null, unique keys, indexes)
- Binds to a **fieldtype**, determining HTML rendering and behavior
- Supports per-field **custom PHP** for model saving and retrieval
- Allows styling and scripting (HTML attributes, JS, CSS)
- Automatically generates Joomla-compliant XML field definitions

### Where Are Fields Used in JCB?
Fields are universal integrated — they are used in, highly structured areas:

- ✅ **Admin Views** (the native Joomla back-end editing views)
- ✅ **Modules** (frontend display configurations)
- ✅ **Plugins** (event-driven integrations)
- ✅ **Component Configurations** (global parameter settings)

### What Can a Field Do?
A Field in JCB can define:

- **Database Type & Schema**: `int`, `varchar`, `json`, custom, nullable, defaults, indexes
- **Permissions**: who can view/edit the field (ACL)
- **Rendering Options**: HTML classes, labels, JS behaviors
- **Model Integration**: how the value is saved or retrieved
- **Dynamic Logic**: PHP hooks for `onGet`, `onSave`, `onPrepareForm`, etc.
- **Fieldtypes**: link to rich behaviors like Model Selects, Subforms, Toggle Switches, Encrypted Fields, etc.

This centralization makes field management efficient and highly reusable.

### Reuse and Sharing
Fields are standalone entities:

- Define once, **reuse across multiple Admin Views**, Modules, or Plugins
- Fields can also be exported and shared via repositories
- JCB will automatically adjust them to fit into each consuming context

This means less duplication, and greater consistency across your entire component structure.

### Versioning and Customization
To update a field:

- Click **"reset"** in the JCB UI to sync with this repository
- Or **fork** this repository, customize the field, and point JCB to your fork

This preserves version control while allowing your own field improvements to live independently.

>Fields define both structure and behavior — they are where your data comes alive.

---
### Index of Fields


 - **1 stop** | [Details](src/field/934eb37b-0fb1-4fed-b3ec-969cd0b364ee) | [Settings](src/field/934eb37b-0fb1-4fed-b3ec-969cd0b364ee/item.json)
 - **2 stop** | [Details](src/field/4a87c014-04ca-4986-8aea-43ed407ff07a) | [Settings](src/field/4a87c014-04ca-4986-8aea-43ed407ff07a/item.json)
 - **3 stop** | [Details](src/field/f68fdba1-62f1-4396-b915-cacc79206db5) | [Settings](src/field/f68fdba1-62f1-4396-b915-cacc79206db5/item.json)
 - **Altitude** | [Details](src/field/bdee9804-cf65-46da-a49a-5397789c801e) | [Settings](src/field/bdee9804-cf65-46da-a49a-5397789c801e/item.json)
 - **Applicant Email** | [Details](src/field/db118eab-2919-48cf-94ca-1d2e463949fd) | [Settings](src/field/db118eab-2919-48cf-94ca-1d2e463949fd/item.json)
 - **Applicant Name** | [Details](src/field/894ecad8-4aa1-4a83-b1c3-06b90eadfe3a) | [Settings](src/field/894ecad8-4aa1-4a83-b1c3-06b90eadfe3a/item.json)
 - **Applicant Phone** | [Details](src/field/b2ac1646-482e-4c2d-a76a-cbef6ab0d285) | [Settings](src/field/b2ac1646-482e-4c2d-a76a-cbef6ab0d285/item.json)
 - **Assistant presence** | [Details](src/field/92b85695-4029-45fb-af26-74d16a4e4e0f) | [Settings](src/field/92b85695-4029-45fb-af26-74d16a4e4e0f/item.json)
 - **Availability** | [Details](src/field/7d158094-5df6-4486-87d9-d1c3f6732ced) | [Settings](src/field/7d158094-5df6-4486-87d9-d1c3f6732ced/item.json)
 - **Base** | [Details](src/field/cf7146a0-8c47-4fec-9490-34287ef14408) | [Settings](src/field/cf7146a0-8c47-4fec-9490-34287ef14408/item.json)
 - **Camp fire** | [Details](src/field/e984295c-77bf-437b-8361-4977646fae4c) | [Settings](src/field/e984295c-77bf-437b-8361-4977646fae4c/item.json)
 - **Camp fire comments** | [Details](src/field/790e3092-af3f-4179-859f-8362a33bff8d) | [Settings](src/field/790e3092-af3f-4179-859f-8362a33bff8d/item.json)
 - **Chief Email** | [Details](src/field/d1ae97bb-4605-4fdf-9231-15f719a9911b) | [Settings](src/field/d1ae97bb-4605-4fdf-9231-15f719a9911b/item.json)
 - **Chief Name** | [Details](src/field/8ebec6c6-2632-4908-9e87-c4a3f4b11979) | [Settings](src/field/8ebec6c6-2632-4908-9e87-c4a3f4b11979/item.json)
 - **Chief Phone** | [Details](src/field/aa55023d-8d8c-43b4-8fec-0084a2f6686d) | [Settings](src/field/aa55023d-8d8c-43b4-8fec-0084a2f6686d/item.json)
 - **Comment** | [Details](src/field/e55e3e80-f07f-4938-9b57-07a8ebe8e7da) | [Settings](src/field/e55e3e80-f07f-4938-9b57-07a8ebe8e7da/item.json)
 - **Confirmation text EN** | [Details](src/field/683adb26-5597-4c78-b1aa-7d6c597dd615) | [Settings](src/field/683adb26-5597-4c78-b1aa-7d6c597dd615/item.json)
 - **Confirmation text IT** | [Details](src/field/4beb0c76-a751-453e-a520-3af5f24996b6) | [Settings](src/field/4beb0c76-a751-453e-a520-3af5f24996b6/item.json)
 - **Consenso_GDPR** | [Details](src/field/e3a70176-a60f-45fc-a27a-099c18887126) | [Settings](src/field/e3a70176-a60f-45fc-a27a-099c18887126/item.json)
 - **Credits** | [Details](src/field/897b1866-93ae-4c77-9d76-2d59fe32fc83) | [Settings](src/field/897b1866-93ae-4c77-9d76-2d59fe32fc83/item.json)
 - **DJ main topic** | [Details](src/field/38cb08ea-ff3b-4485-a623-dff243262632) | [Settings](src/field/38cb08ea-ff3b-4485-a623-dff243262632/item.json)
 - **DJ_decision** | [Details](src/field/bf532525-e94e-46d5-ad2b-3a340284763e) | [Settings](src/field/bf532525-e94e-46d5-ad2b-3a340284763e/item.json)
 - **DJ_note** | [Details](src/field/0e41b35c-71f5-4a09-810a-1e0c67c5594f) | [Settings](src/field/0e41b35c-71f5-4a09-810a-1e0c67c5594f/item.json)
 - **DJ_project** | [Details](src/field/d8949125-db0d-4c30-bca2-df19e4d1f445) | [Settings](src/field/d8949125-db0d-4c30-bca2-df19e4d1f445/item.json)
 - **DJ_topic** | [Details](src/field/d0dcaaab-2299-41eb-bf41-322085b7458a) | [Settings](src/field/d0dcaaab-2299-41eb-bf41-322085b7458a/item.json)
 - **Date (required)** | [Details](src/field/03995043-13fb-4ec7-bc66-e13434425a06) | [Settings](src/field/03995043-13fb-4ec7-bc66-e13434425a06/item.json)
 - **Eight stop** | [Details](src/field/b3974c81-418c-4117-8403-4463c492c69f) | [Settings](src/field/b3974c81-418c-4117-8403-4463c492c69f/item.json)
 - **Electricity** | [Details](src/field/85beced9-a24c-4797-a94b-5aa7c460076e) | [Settings](src/field/85beced9-a24c-4797-a94b-5aa7c460076e/item.json)
 - **Electricity_comments** | [Details](src/field/e302de6a-6249-4ced-9894-ee0cf9a79e28) | [Settings](src/field/e302de6a-6249-4ced-9894-ee0cf9a79e28/item.json)
 - **Fifth stop** | [Details](src/field/ed30c695-5d2c-41b1-8849-6e75d2a7554a) | [Settings](src/field/ed30c695-5d2c-41b1-8849-6e75d2a7554a/item.json)
 - **Fourth stop** | [Details](src/field/e9cd8058-7643-43d4-9738-d7138ed7039e) | [Settings](src/field/e9cd8058-7643-43d4-9738-d7138ed7039e/item.json)
 - **GDPR consent** | [Details](src/field/4f0010ab-f9e5-473a-baa1-04a563d15769) | [Settings](src/field/4f0010ab-f9e5-473a-baa1-04a563d15769/item.json)
 - **GDPR consent note** | [Details](src/field/6bfc91e8-23b3-495b-80bd-67818d4bcb96) | [Settings](src/field/6bfc91e8-23b3-495b-80bd-67818d4bcb96/item.json)
 - **GDPR consent note** | [Details](src/field/4e1c0103-430b-4772-96ed-746e0c9beb19) | [Settings](src/field/4e1c0103-430b-4772-96ed-746e0c9beb19/item.json)
 - **Group** | [Details](src/field/0d4a5caa-2199-4fb1-b07f-bd8071d71dbe) | [Settings](src/field/0d4a5caa-2199-4fb1-b07f-bd8071d71dbe/item.json)
 - **HPMail** | [Details](src/field/14f0e1fc-a23a-4a69-a4c0-b494cbbe6ea7) | [Settings](src/field/14f0e1fc-a23a-4a69-a4c0-b494cbbe6ea7/item.json)
 - **Heating** | [Details](src/field/fd05b628-8b23-42fc-aacc-78ebcf96ea60) | [Settings](src/field/fd05b628-8b23-42fc-aacc-78ebcf96ea60/item.json)
 - **Heating_comments** | [Details](src/field/cf695cba-a05d-422d-9886-d964feaad393) | [Settings](src/field/cf695cba-a05d-422d-9886-d964feaad393/item.json)
 - **Identification code** | [Details](src/field/68699537-3391-400c-af78-177327570b4e) | [Settings](src/field/68699537-3391-400c-af78-177327570b4e/item.json)
 - **Image** | [Details](src/field/3df662f4-5924-483e-8636-24c2ed4f27bf) | [Settings](src/field/3df662f4-5924-483e-8636-24c2ed4f27bf/item.json)
 - **Is a Stop for hikes** | [Details](src/field/4009e4de-947e-4913-9154-2292f0f18e28) | [Settings](src/field/4009e4de-947e-4913-9154-2292f0f18e28/item.json)
 - **Kitchen** | [Details](src/field/7b541f51-6f3f-4f78-a8b4-2dd3009714d7) | [Settings](src/field/7b541f51-6f3f-4f78-a8b4-2dd3009714d7/item.json)
 - **Kitchen_comments** | [Details](src/field/f8c6ddf1-eee0-408d-9634-b7ff3b19193f) | [Settings](src/field/f8c6ddf1-eee0-408d-9634-b7ff3b19193f/item.json)
 - **Komoot_embed_code** | [Details](src/field/fa66abdf-89d9-452d-b68e-353c78a630f2) | [Settings](src/field/fa66abdf-89d9-452d-b68e-353c78a630f2/item.json)
 - **Latitude (decimal)** | [Details](src/field/b83771c3-ffd1-4827-a41d-a633873517c7) | [Settings](src/field/b83771c3-ffd1-4827-a41d-a633873517c7/item.json)
 - **Location** | [Details](src/field/44ac0436-5edb-4787-acea-afc18da84380) | [Settings](src/field/44ac0436-5edb-4787-acea-afc18da84380/item.json)
 - **Long description** | [Details](src/field/382f24f4-aea2-448e-927c-99d89bb6ed40) | [Settings](src/field/382f24f4-aea2-448e-927c-99d89bb6ed40/item.json)
 - **Long description** | [Details](src/field/048ef402-65a6-443f-9e3a-1ac67dcd0bf6) | [Settings](src/field/048ef402-65a6-443f-9e3a-1ac67dcd0bf6/item.json)
 - **Longitude (decimal)** | [Details](src/field/2c6061d1-eb07-4f29-858b-21e4439b237b) | [Settings](src/field/2c6061d1-eb07-4f29-858b-21e4439b237b/item.json)
 - **Name** | [Details](src/field/ea8871b6-4f71-480b-bbd7-0d71322c6464) | [Settings](src/field/ea8871b6-4f71-480b-bbd7-0d71322c6464/item.json)
 - **Name** | [Details](src/field/dee8a359-09d8-4821-884a-58ed0e62b0cf) | [Settings](src/field/dee8a359-09d8-4821-884a-58ed0e62b0cf/item.json)
 - **Ninth stop** | [Details](src/field/2a0bda5d-0076-4f48-9f95-51742c73b564) | [Settings](src/field/2a0bda5d-0076-4f48-9f95-51742c73b564/item.json)
 - **Nominativo** | [Details](src/field/dc93581e-d403-4783-94fb-02a0434ee677) | [Settings](src/field/dc93581e-d403-4783-94fb-02a0434ee677/item.json)
 - **Note** | [Details](src/field/87eeb263-755b-4eb5-8ac9-a2388ef732f0) | [Settings](src/field/87eeb263-755b-4eb5-8ac9-a2388ef732f0/item.json)
 - **Notes** | [Details](src/field/9d0d2d16-9217-4b0f-af59-7eec860a1d53) | [Settings](src/field/9d0d2d16-9217-4b0f-af59-7eec860a1d53/item.json)
 - **Numero di partecipanti** | [Details](src/field/00b0919f-2952-4f79-a24f-017b4b60b426) | [Settings](src/field/00b0919f-2952-4f79-a24f-017b4b60b426/item.json)
 - **Numero di tendine** | [Details](src/field/9b7182d1-5dd1-42b1-927e-f56990db2130) | [Settings](src/field/9b7182d1-5dd1-42b1-927e-f56990db2130/item.json)
 - **Participants** | [Details](src/field/7f496a03-f125-4379-af46-1cec6b335b13) | [Settings](src/field/7f496a03-f125-4379-af46-1cec6b335b13/item.json)
 - **Path** | [Details](src/field/eee94b56-e5d2-4dbc-b576-8f0a676de8b4) | [Settings](src/field/eee94b56-e5d2-4dbc-b576-8f0a676de8b4/item.json)
 - **Pernottamento** | [Details](src/field/a557e91b-e337-4786-9a6c-e6d849a5e4bb) | [Settings](src/field/a557e91b-e337-4786-9a6c-e6d849a5e4bb/item.json)
 - **Place** | [Details](src/field/7650ce92-9234-4805-a2b0-a083eb910a2d) | [Settings](src/field/7650ce92-9234-4805-a2b0-a083eb910a2d/item.json)
 - **Place** | [Details](src/field/38b8ba46-7137-4d4d-9da4-2c67b4e5c6a3) | [Settings](src/field/38b8ba46-7137-4d4d-9da4-2c67b4e5c6a3/item.json)
 - **Place_altitude** | [Details](src/field/90bae545-7186-4555-bfbc-6c135ae72898) | [Settings](src/field/90bae545-7186-4555-bfbc-6c135ae72898/item.json)
 - **Place_id** | [Details](src/field/143b101b-a9c9-41eb-9f23-ebf9e9b1146b) | [Settings](src/field/143b101b-a9c9-41eb-9f23-ebf9e9b1146b/item.json)
 - **Places inside** | [Details](src/field/00ea1e01-ff68-4feb-8649-68c63d4e062c) | [Settings](src/field/00ea1e01-ff68-4feb-8649-68c63d4e062c/item.json)
 - **Places outside** | [Details](src/field/aaf3f211-ba95-45cc-a2a1-881d6ea35d50) | [Settings](src/field/aaf3f211-ba95-45cc-a2a1-881d6ea35d50/item.json)
 - **Region** | [Details](src/field/db6726f4-439d-4c4c-9a9b-63544a1509ba) | [Settings](src/field/db6726f4-439d-4c4c-9a9b-63544a1509ba/item.json)
 - **Reservation type** | [Details](src/field/3e4b3b64-2397-4ce3-9ae8-568c174bd576) | [Settings](src/field/3e4b3b64-2397-4ce3-9ae8-568c174bd576/item.json)
 - **Rest rooms** | [Details](src/field/d3a5af2d-6b37-49ba-a4b6-0940501091f8) | [Settings](src/field/d3a5af2d-6b37-49ba-a4b6-0940501091f8/item.json)
 - **Rest rooms checkbox** | [Details](src/field/7b8c2df6-7725-4d31-ac4f-adf9d4e3b5a7) | [Settings](src/field/7b8c2df6-7725-4d31-ac4f-adf9d4e3b5a7/item.json)
 - **Rest rooms comments** | [Details](src/field/cca6eefd-e461-430b-9213-62255017eb5d) | [Settings](src/field/cca6eefd-e461-430b-9213-62255017eb5d/item.json)
 - **Salita** | [Details](src/field/335a62e8-85bb-4100-b4a6-7a8766e2ef05) | [Settings](src/field/335a62e8-85bb-4100-b4a6-7a8766e2ef05/item.json)
 - **Security rules** | [Details](src/field/e5acc3ed-593b-4318-a3fd-47a82e47bf45) | [Settings](src/field/e5acc3ed-593b-4318-a3fd-47a82e47bf45/item.json)
 - **Seventh stop** | [Details](src/field/aae1f2fc-19c1-420d-af91-b79efa778ba2) | [Settings](src/field/aae1f2fc-19c1-420d-af91-b79efa778ba2/item.json)
 - **Short Description** | [Details](src/field/c9896d41-82cf-42da-873f-2b7c59e22b81) | [Settings](src/field/c9896d41-82cf-42da-873f-2b7c59e22b81/item.json)
 - **Sixth stop** | [Details](src/field/adc03eca-4944-4244-a993-a6c30692fc23) | [Settings](src/field/adc03eca-4944-4244-a993-a6c30692fc23/item.json)
 - **Status** | [Details](src/field/91b16b60-83b0-4eb5-8a0b-3300158962ce) | [Settings](src/field/91b16b60-83b0-4eb5-8a0b-3300158962ce/item.json)
 - **Stop** | [Details](src/field/2d01d455-4120-45bf-bce3-eba4354989c0) | [Settings](src/field/2d01d455-4120-45bf-bce3-eba4354989c0/item.json)
 - **Stop Base** | [Details](src/field/84110b1b-80e0-4edc-9706-9ec5ca0a5cb7) | [Settings](src/field/84110b1b-80e0-4edc-9706-9ec5ca0a5cb7/item.json)
 - **Telephone** | [Details](src/field/096fd1f5-480a-4a8b-98cf-4fceac5e7999) | [Settings](src/field/096fd1f5-480a-4a8b-98cf-4fceac5e7999/item.json)
 - **Tenth stop** | [Details](src/field/a43b487c-51d6-4264-8925-067e3368bcbe) | [Settings](src/field/a43b487c-51d6-4264-8925-067e3368bcbe/item.json)
 - **Ticket** | [Details](src/field/21b70996-751c-4351-bccb-17805ed80880) | [Settings](src/field/21b70996-751c-4351-bccb-17805ed80880/item.json)
 - **Title** | [Details](src/field/b23d5436-7a95-4ec3-8548-782544a53883) | [Settings](src/field/b23d5436-7a95-4ec3-8548-782544a53883/item.json)
 - **Trek** | [Details](src/field/ad024e94-3ce7-41cb-80c3-9b44bc9387d5) | [Settings](src/field/ad024e94-3ce7-41cb-80c3-9b44bc9387d5/item.json)
 - **Trek_modal** | [Details](src/field/69563472-c476-4bfc-b249-5add27909a68) | [Settings](src/field/69563472-c476-4bfc-b249-5add27909a68/item.json)
 - **Unit type** | [Details](src/field/50f8c0c6-60ef-4b2f-a4ab-35d7262cb37f) | [Settings](src/field/50f8c0c6-60ef-4b2f-a4ab-35d7262cb37f/item.json)
 - **Water comments** | [Details](src/field/7b9ada22-e39d-4ed6-8486-a0d81f31a709) | [Settings](src/field/7b9ada22-e39d-4ed6-8486-a0d81f31a709/item.json)
 - **Welcome message EN** | [Details](src/field/6601f4a7-328f-4ba3-b3db-42ca9b4d5734) | [Settings](src/field/6601f4a7-328f-4ba3-b3db-42ca9b4d5734/item.json)
 - **Welcome message IT** | [Details](src/field/73be6587-8248-4c25-81f6-b02f8c90e32e) | [Settings](src/field/73be6587-8248-4c25-81f6-b02f8c90e32e/item.json)
 - **email** | [Details](src/field/8cc3a33c-7e37-44c4-8993-4168cb0cb15a) | [Settings](src/field/8cc3a33c-7e37-44c4-8993-4168cb0cb15a/item.json)
 - **ta** | [Details](src/field/96d63e51-c004-42f0-8dd4-ffd711ad391e) | [Settings](src/field/96d63e51-c004-42f0-8dd4-ffd711ad391e/item.json)
 - **tb** | [Details](src/field/64dc5d42-2334-46e7-8372-e1b5e2ac9424) | [Settings](src/field/64dc5d42-2334-46e7-8372-e1b5e2ac9424/item.json)

### All used in [Joomla Component Builder](https://www.joomlacomponentbuilder.com) - [Source](https://git.vdm.dev/joomla/Component-Builder) - [Mirror](https://github.com/vdm-io/Joomla-Component-Builder) - [Download](https://git.vdm.dev/joomla/pkg-component-builder/releases)

---
[![Joomla Volunteer Portal](https://img.shields.io/badge/-Joomla-gold?logo=joomla)](https://volunteers.joomla.org/joomlers/1396-llewellyn-van-der-merwe "Join Llewellyn on the Joomla Volunteer Portal: Shaping the Future Together!") [![GitHub](https://img.shields.io/badge/-Git-181717?logo=git)](https://github.com/joomengine "Build premium Joomla extensions with JoomEngine on GitHub: Help us raise Joomla extension standards!") [![Octoleo](https://img.shields.io/badge/-Octoleo-black?logo=linux)](https://git.vdm.dev/octoleo "--quiet") [![Llewellyn](https://img.shields.io/badge/-Llewellyn-ffffff?logo=gitea)](https://git.vdm.dev/Llewellyn "Collaborate and Innovate with Llewellyn on Git: Building a Better Code Future!") [![Telegram](https://img.shields.io/badge/-Telegram-blue?logo=telegram)](https://t.me/Joomla_component_builder "Join Llewellyn and the Community on Telegram: Building Joomla Components Together!") [![Mastodon](https://img.shields.io/badge/-Mastodon-9e9eec?logo=mastodon)](https://joomla.social/@llewellyn "Connect and Engage with Llewellyn on Joomla Social: Empowering Communities, One Post at a Time!") [![X (Twitter)](https://img.shields.io/badge/-X-black?logo=x)](https://x.com/llewellynvdm "Join the Conversation with Llewellyn on X: Where Ideas Take Flight!") [![GitHub](https://img.shields.io/badge/-GitHub-181717?logo=github)](https://github.com/Llewellynvdm "Build, Innovate, and Thrive with Llewellyn on GitHub: Turning Ideas into Impact!") [![YouTube](https://img.shields.io/badge/-YouTube-ff0000?logo=youtube)](https://www.youtube.com/@OctoYou "Explore, Learn, and Create with Llewellyn on YouTube: Your Gateway to Inspiration!") [![n8n](https://img.shields.io/badge/-n8n-black?logo=n8n)](https://n8n.io/creators/octoleo "Effortless Automation and Impactful Workflows with Llewellyn on n8n!") [![Docker Hub](https://img.shields.io/badge/-Docker-grey?logo=docker)](https://hub.docker.com/r/octoleo/joomengine "JoomEngine on Docker: Containerize Your Creativity!") [![Open Collective](https://img.shields.io/badge/-Donate-green?logo=opencollective)](https://opencollective.com/joomla-component-builder "Donate towards JCB: Help Llewellyn financially so he can continue developing this great tool!") [![GPG Key](https://img.shields.io/badge/-GPG-blue?logo=gnupg)](https://git.vdm.dev/Llewellyn/gpg "Unlock Trust and Security with Llewellyn's GPG Key: Your Gateway to Verified Connections!")