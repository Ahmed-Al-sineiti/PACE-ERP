<p align="center">
  <img src="assets/pace-network.svg" alt="PACE hub network: 1 sorting center in Obour, 33 hubs, 7 regions and 39 lanes, with parcels moving along the lanes" width="100%">
</p>

<h1 align="center">PACE ERP</h1>

<p align="center">
  <b>Parcel And Courier Enterprise</b><br>
  One ERP for Egypt's shipping companies. Every shipment, from pickup to the customer's door.
</p>

<p align="center">
  <a href="https://ahmed-al-sineiti.github.io/PACE-ERP/case-study/"><b>▶ Read the case study</b></a>
  &nbsp;·&nbsp;
  <a href="https://ahmed-al-sineiti.github.io/PACE-ERP/assets/pace-network.html"><b>Open the interactive network map</b></a>
  &nbsp;·&nbsp;
  <a href="https://claude.ai/artifact/DcRq3xpfLxeUhbJ6Qo4BGi"><b>Design system kit</b></a>
</p>

<h3 align="center">The case study</h3>

<p align="center">
  From desk research and personas to swimlanes, wireframes and the final interface of every product.
</p>

<p align="center">
  <a href="https://ahmed-al-sineiti.github.io/PACE-ERP/case-study/">
    <img src="assets/case-study-cover.jpg" alt="Cover of the PACE case study: the PACE mark and the Hub Operations dashboard on a laptop" width="100%">
  </a>
</p>

<p align="center">
  <a href="https://ahmed-al-sineiti.github.io/PACE-ERP/case-study/"><b>▶ Read the full case study</b></a><br>
  <sub>Opens as a web page. Best viewed on a laptop or desktop screen.</sub>
</p>

<h3 align="center">The network</h3>

<p align="center">
  <a href="https://ahmed-al-sineiti.github.io/PACE-ERP/assets/pace-network.html">
    <img src="assets/pace-network-tour.gif" alt="A tour of the interactive map: zoom into Greater Cairo and the Delta, colour hubs by region, search for a hub and read its lanes" width="100%">
  </a>
</p>

<h3 align="center">Inside a hub: the live bin map</h3>

<p align="center">
  The Hub Operations dashboard, and the <b>Hub now</b> map that sits on it: every sort bin as a 3D block, sized by volume.
</p>

<p align="center">
  <img src="assets/hub-ops-dashboard-wireframe.png" alt="Wireframe of the Hub Operations dashboard: KPI cards, the Needs attention list, the Hub now map and the Next 2 hours timeline" width="85%">
</p>

<p align="center">
  <a href="https://ahmed-al-sineiti.github.io/PACE-ERP/assets/hub-now.html">
    <img src="assets/hub-now-tour.gif" alt="The Hub now map in use: switch height and labels, click a section or part to open it, flip to the data view" width="85%">
  </a>
</p>

<p align="center">
  <a href="https://ahmed-al-sineiti.github.io/PACE-ERP/assets/hub-now.html"><b>▶ Open the interactive Hub now map</b></a><br>
  <sub>Sample data. Click a section or a part, change Height and Labels, switch between Map and Data.</sub>
</p>

---

**PACE** stands for **Parcel And Courier Enterprise**: an ERP for shipping and courier companies in Egypt.

**Repository:** https://github.com/Ahmed-Al-sineiti/PACE-ERP

## Project Overview

Parcel delivery companies in Egypt move thousands of parcels a day between merchants, branches and customers. When the work is spread across spreadsheets, phone calls and separate tools, parcels get lost, branches don't know what they hold, and nobody can see where a shipment is right now.

PACE is a unified ERP that a shipping company runs its daily work on: one system that follows every parcel from the moment a merchant requests a pickup until it reaches the customer or returns to the merchant. It covers the merchant portal, pickup and delivery dispatch, the courier app, hub operations (receiving, sorting and transfers between branches), master data, finance, and a public tracking page where customers follow their shipments. All modules share one set of statuses, events, permissions and an audit log.

The graduation deliverable is the full UX and UI design of every module: research, personas, swimlanes, information architecture, user flows, wireframes, the design system and the final interface, with a clickable prototype in Figma. Building the product in code, as an MVP tested with real shipping companies, continues in the **Mega Project**.

The system is built on a realistic network: one sorting center in Obour, 33 hubs across Egypt's 7 economic regions, and coverage of 344 official districts (qism/markaz) using official government codes.

![PACE at a glance: track every shipment end to end, 7 modules on one shared Core, 1 sorting center, 33 hubs, 7 regions, 344 districts](assets/pace-infographic.png)

### Network design: from route sketch to live map

The network started as a route plan drawn on a map (left), then became a map generated from the project's master data (right): every hub and lane comes straight from the Locations and Lanes tables.

<table>
  <tr>
    <td width="42%" valign="top">
      <img src="assets/pace-network-routes.png" alt="The original hub network route plan drawn on a map of Egypt">
      <br><sub><b>Route plan</b> · drawn in Google My Maps. Map data © Google.</sub>
    </td>
    <td width="58%" valign="top">
      <img src="assets/pace-network.svg" alt="The same network generated from the Locations and Lanes tables, with parcels in transit">
      <br><sub><b>Generated map</b> · built from the Locations and Lanes tables, <a href="https://ahmed-al-sineiti.github.io/PACE-ERP/assets/pace-network.html">open it interactive</a>.</sub>
    </td>
  </tr>
</table>

## Team Members

| Name | Role / Module |
|---|---|
| Ahmed Mohamed Abdelsllam Alsineiti | **Team Leader** – Core + Operations (Hub Operations: receiving, sorting, transfers, inventory) |
| Ahlam Magdy Abdelmonem Taha | Merchant Portal |
| Bardis Mohamed Mohamed AbdelHamid | Operations (Pickup & Delivery Dispatch) + Customer Tracking |
| Arwa Osama Hamed Aboudeba | Courier App |
| Ahmed Mohammed Mohammed Alkady | Finance |
| Renad Abdelraheem Abdelhameed Kamel | Master Data |

## Instructor

Mohamed Kamar

## Project Objectives

1. Track every parcel end to end, from pickup request to delivery or return, with a clear status and event history at every step.
2. Give each user group (merchants, couriers, hub staff, dispatchers, finance, admins) the screens and permissions it needs, and nothing more.
3. Model a real hub-and-spoke delivery network for Egypt, with routing rules, delivery time estimates (SLA) and remote-area handling.
4. Keep data consistent across modules through shared master data, unified statuses and a full audit log.
5. Reduce lost parcels and delays by making custody clear: at any moment, one hub or one courier is responsible for each parcel.

## Project Scope

### In scope
- **Core:** parcel statuses, events, permissions, audit log and shared glossary.
- **Merchant Portal:** creating shipments, pickup requests, tracking and merchant reports.
- **Operations**, split into two parts:
  - **Hub Operations:** receiving and sorting at hubs, transfers between hubs, hub inventory.
  - **Pickup & Delivery Dispatch:** assigning pickup and delivery tasks to couriers.
- **Courier App:** pickup and delivery tasks, scanning and proof of delivery.
- **Customer Tracking:** a public web page where the customer enters a tracking number and follows the shipment status until delivery.
- **Master Data:** locations, areas, lanes and other shared reference data.
- **Finance:** cash on delivery (COD) collection, merchant settlements and fees.
- **Network design:** hubs, sorting center, coverage areas, lanes and delivery times.
- **Clickable prototype:** the main flows linked in Figma.
- **Next, in the Mega Project:** the front-end build of every module, then an MVP tested with real shipping companies.

### Out of scope
- Backend, real database and APIs (planned for the Mega Project).
- International shipping and customs.
- Warehousing and fulfillment for merchants.
- Fleet maintenance and HR / payroll.
- Integration with real payment gateways or real carrier APIs.

## Project Plan (1 Sep – 4 Dec 2026)

| When | Focus | Main deliverables |
|---|---|---|
| **September – mid October** | Research & foundations | Research of Egypt's parcel delivery market, competitive analysis, user groups, personas, shared statuses and events, glossary, module boundaries |
| **October – early November** | Information architecture & network | Delivery network (hubs, lanes, coverage, delivery times), master data structure, permissions, sitemap for each module |
| **November** | Swimlanes, user flows & wireframes | Swimlanes for every role, end-to-end flows (pickup, sorting, transfer, delivery, returns, settlements), exception handling, wireframes |
| **Last two weeks of November** | UI & design system | High-fidelity UI for every product, the shared PACE design system, a clickable prototype in Figma |
| **5 December** | Graduation discussion | The case study and the presentation |
| **Next** | Mega Project | Front-end build, MVP, and field testing with shipping companies |

## Design System

The PACE design system kit (tokens, components and guidelines) is the visual reference for all modules:

**PACE kit:** https://claude.ai/artifact/DcRq3xpfLxeUhbJ6Qo4BGi

## Figma Designs

- [PACE ERP](https://www.figma.com/design/exP0R76anYWOQX55dEkDUR/PACE-ERP?node-id=26-2)
- [Merchant & Courier](https://www.figma.com/design/iDFyxlJJnjhygLKQrPHWY0/Maechent-and-Courier?node-id=0-1&p=f&t=EUeAKMGTczsMqS6r-0)
- [PACE Board](https://www.figma.com/board/GriYWDOfWsSqWvOYT3BTiT/PACE-·-Board?node-id=0-1&t=EUeAKMGTczsMqS6r-1)
