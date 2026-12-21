# Agam Spaces Studio: feedback build

*Spaces that become part of the story.* Agam Spaces Studio is the new name of the planner (27 Oct 2026, build 4.0; current build 6.4, 5 Dec 2026): the app title, header, install name, sign-in, SketchUp extension, machine files and printed documents use it, and the default tagline on printed documents is "Spaces that become part of the story" (change it in Masters › Branding).

This folder is a complete, self-contained website. It has no server code and no build step, and it loads nothing from the internet except the Outfit font (the page falls back to a system font when offline) and, only when a tester uses it, the OpenAI API for AI renders and planning.

## Put it online (pick one)

**Netlify Drop (about 2 minutes, free)**
1. Go to https://app.netlify.com/drop and sign in.
2. Drag this whole `agam-planner` folder onto the page.
3. Netlify gives you a link such as `https://agam-planner-xyz.netlify.app`. Share that link with the testers.
   To publish an update later, open the site in Netlify → Deploys → drag the new folder in.

**GitHub Pages**
1. Create a repository and upload the contents of this folder (index.html must be at the top level).
2. Settings → Pages → Deploy from branch → `main` / root. The link appears after a minute.

**Your own web server or intranet**
Copy the folder to any web server (Apache, Nginx, IIS, a hosting control panel's `public_html`). Nothing needs configuring.

**Local test without hosting**
Double-click `index.html`. It works from the file system in Chrome and Edge (install and offline use need a hosted https link, see "New in 2.5"). Hosting is still better for testers, because every tester then opens the same link.

> The sample data includes your company and GST details from Masters. If the link will be public, remove or edit those in `data/seed.js` first, or add password protection (Netlify: Site configuration → Access control).

## How testers use it
- On their first visit the first person sets up sign-in (name and PIN) and becomes the super-admin; everyone else is added in Masters › Users & roles and signs in with their own PIN. Everything they do stays **only in their own browser**. Testers do not see each other's work.
- The **Feedback** button (bottom right, on every screen) records the type, priority, a 1–5 rating, the comment, the screen and project they were on, and a screenshot.
- **Feedback → My feedback → Export** downloads one ZIP file: an Excel sheet with one row per item, a `screenshots` folder, and `feedback.json`. They send the ZIP to you by email or WhatsApp.
- The **Data** button in the header lets testers back up their work, move it to another browser, or reset to the sample projects.

## New in 6.4: From plan to home (5 Dec 2026)

**Design › Story.** The design opens as a drawing sheet: the plan with dark wall outlines, room names with area and size, gridline bubbles, overall dimensions, a north arrow and a title block (project, drawing, scale, sheet A-101 with the revision). Scroll, and the walls and units rise into 3D. The camera then walks space by space. Each space is painted from line drawing to finished materials behind a moving "Built | Drawn" line. A tag shows the space number, name, size and unit count. The marker opens the space's file (size, area, units, look, laminate and handles). A counter ("03 / 18 spaces"), a list of spaces you can jump to and an eye-height ruler show where you are. It ends outside with an aerial view, then a closing page with WhatsApp, call and email. Rooms are placed as on the floor plan when the spaces are marked on it (Brief & site); otherwise they are laid out in a grid.
- **Download story** / **Share…** gives one HTML file (about 1–3 MB) to send on WhatsApp or email. No prices, costs or factory data.
- **Showcase page**: the same story for the website and prospects, with no customer name, project code or address. Its title is the showcase title you type on the bar, or "A home in <city>". With the team server, its button is **Start a project** and opens the website chat; otherwise it is WhatsApp. **Showcase project** marks the project, which then shows a Showcase pill on the Projects list.
- **Customer page**: Home now opens with "Your home starts as *a plan.*" and **Watch your home rise**, the same story for that project. It uses the units already in the page for View in your room. Make the customer page again to add it.
- Floors, walls and paving use textures drawn in the browser (free, no image files), so the pages work offline. Fonts (Instrument Serif, IBM Plex Mono, Outfit) load from Google Fonts when online and fall back to system fonts.

**Paper look.** The studio now uses a warm drawing-paper background with a faint grain, a drafting grid behind the 3D view, serif page headings and mono table headings. Switch back per browser in Masters › Branding › **Studio look** (Paper or Classic). Dark mode is unchanged.

**Drawing-sheet title blocks.** 2D drawings PDFs have a new title block (brand, space, project, code, customer, drawing, scale, date, sheet A-101, A-102… with the revision, spec). The quotation cover has a serif heading and a sheet strip (project, document, scale, quotation number with revision). The floor plan card in Brief & site shows the same title block.

Quotes, BOMs and machine files are unchanged.

## New in 6.3: Commercial, healthcare and hospitality projects (13 Nov 2026)

**Project › Brief & site** (the Discover stage) starts with **Project category**: Residential, Commercial, Healthcare or Hospitality. The category decides which space types, and so which product library, the space pickers in Brief & site and Design offer. Existing projects are Residential and nothing in them changes; spaces from another category stay in a project and keep their products. The register shows a pill for non-residential projects.
- **Commercial** (40 products): office workstations, cabin / manager room, conference room, reception, office pantry, retail store, salon. Linear and face-to-face bench workstations, privacy screens, pedestals, overhead and side storage, staff lockers, executive desks, credenzas, filing cabinets, conference tables, reception and cash counters, display units, gondolas, slat walls, styling stations.
- **Healthcare** (31 products): clinic / consultation room, dental clinic, pharmacy, diagnostic lab, patient ward, nurse station. Doctor desks, clinic sink bases and wall cabinets, lockable supplies cabinets, dental side and sterilisation cabinets, medicine racks and drawer units, pharmacy counters, lab benches, bedside lockers, nurse-station counters.
- **Hospitality** (37 products): yoga studio, gym / fitness studio, hotel room, restaurant / café, spa, co-working lounge. Yoga mat racks, prop cubbies, member lockers, shoe benches, slat wall panels, locker-room benches, hotel wardrobes, minibar units, headboards, café back and service counters, banquettes, treatment cabinets, hot-desk benches.
- Every product is built by the same engine as the kitchens and wardrobes, so it has 3D, elevations, quote lines, BOM, cut-list, labels and machine files. Standard Indian commercial sizes (e.g. 1200 × 600 mm workstations at 750 mm). **Add space** with "Auto-plan" lays out a starting design for each new space type.
- **Rates** come from the rate card. New fittings (wire manager tray, desk power box, digital locker lock, medicine bins, dispenser holder, ventilation grille, instrument tray) and the antibacterial laminate have placeholder rates marked **verify** in Masters › Material master until you enter a supplier rate.
- **Healthcare defaults:** antibacterial white laminate (new finish "Antibacterial (hygienic)"), G-profile handles, BWP boards where there is a sink. **Design intelligence › Wellness checks** adds **Healthcare hygiene** (non-blocking): antibacterial fronts, handle-less fronts, BWP near sinks, open shelves, 2 mm edge band with rounded corners, with one-click fixes. Desk ergonomics checks cover the new desks.
- **Marketing:** segments are now Residential, Commercial, Healthcare, Hospitality and Villa. New property types (salon, clinic / hospital, pharmacy / lab, hotel, restaurant / café, yoga / fitness studio, spa, co-working) set the segment. The website chat asks about "Clinic / hospital" and "Hotel / café / studio" too (re-deploy the team server worker to use it there).

## New in 6.2: Design intelligence (13 Nov 2026)

**Project › Design intelligence**, in the Design & Price stage next to Design, replaces the Vastu tab. An Overview shows one tile per area; Vastu is now one of its sub-tabs. Nothing here blocks the design: every check can be switched off or marked as accepted by the customer.
- **Style.** A 12-step picture quiz (rooms, colours, wood, finish, handles, storage, patterns, accents, light, household, upkeep, budget) at the Brief stage, saved as structured data with a one-line profile. **Apply to the design** sets the shade, finish, handles and theme. A mood board pins shades, themes, notes and the customer's photos. **Export style data** gives every project's answers in one Excel file. Customers can also take the quiz on their customer page; offline, they send a `STYLE:` code on WhatsApp that you paste back in.
- **Concept board.** Four images per space before the detailed design. With the OpenAI key (Masters › AI rendering) they are AI images from the style profile and the room; without it, a collage of theme renders, a material board and a mood collage. Liked images show on the customer page, where the customer can tap ♥.
- **Recommendations.** Finishes, handles, boards, hardware brand and products used in similar approved projects (style, budget band, city, property type), with **Add** and **Use this finish** buttons. While your own history is thin, 48 sample projects are mixed in and marked "sample"; switch them off on the tab.
- **Sustainability.** Each board, laminate and edge band has an eco rating in Masters › Material master: emission class E0/E1/E2, low-VOC, FSC/PEFC and recycled content (also in bulk edit and the Excel export/import). Ratings not yet entered are typical values, marked "estimated, verify with supplier certificate". New spaces get the greener option by default when it costs at most 10% more. The project gets an A–E grade and a 0–100 score, shown under the itemised quote and printed on the quotation PDF (switchable).
- **Wellness checks.** Lighting plan (lux by room, warm/neutral/cool day schedule for circadian lighting, optional LED lines added to Additional requirements), ergonomics (worktop, desk and vanity heights, clearances), acoustics for work-from-home rooms (echo time and panel area), senior-friendly items (grab bars, anti-skid floors, shelf heights, wheelchair clearance) and biophilic décor (12 new plant and natural-material reference items, with **Place a plant**). Senior and work-from-home checks switch on from the quiz and the brief. **Wellness report (PDF)** for the customer.
- **Team server:** re-deploy the worker for the customer page's quiz and ♥ (server/README.md).

## New in 6.1: Website chat that qualifies leads (11 Nov 2026)

**Marketing › Website chat.** A chat assistant for the company website. It asks each visitor their name, WhatsApp number, city and area, property type, what they want done, budget, move-in timeline and floor plan (photo or PDF upload), then offers a free site visit with a day and time slot. It speaks English, Hindi and Tamil, and replies in the language the visitor writes. At the end the visitor gets **Chat on WhatsApp** (with their answers already typed in) and **Call us**.
- **Leads land on Marketing › Leads** as "Website chat" leads, with scope, segment (from the property type), budget band and city filled in, and a **Chat** button that shows the whole conversation, the site visit and the floor plan. A visitor who leaves after giving their number is still kept, and the same lead fills in as they answer more.
- **Qualified and hot.** Qualified = in a city you serve, budget at or above your minimum, moving in within 6 months. Hot = qualified and moving in within 3 months, or a site visit booked. Set the cities and the minimum on the tab. A Qualified mark you change by hand is never overwritten.
- **AI.** With the team server, the chat uses Claude (or OpenAI) with the company's key kept on the server, never in the app or the website. It answers simple questions from the facts you write on the tab and never quotes prices. A monthly spend cap (default ₹2,000) stops the AI; the chat then carries on with scripted questions, which is also how it runs without a key.
- **Alerts.** Studio devices show a notice for each hot lead. With a free CallMeBot key on the server, each hot lead also goes to the sales WhatsApp number.
- **On the website:** one line, `<script src="https://<team server>/chat.js" async></script>`, plus a chat link (`https://<team server>/chat`) for Instagram, Facebook and Google Business. Steps in server/README.md.
- **Before the server is live:** the tab gives an Apps Script for a Google Sheet (and optional email), a chat file and a chat page to download with your settings, and an import for the sheet. **Try the chat** opens the chat inside the studio; its lead is marked "Preview test".

## New in 6.1: Shareable 3D walkthrough (11 Nov 2026)

**Shareable 3D walkthrough** (Design › Share walkthrough, or Themes & render › Share walkthrough). A page for clients and NRI buyers with no sign-in: it opens at eye height in the first room; drag to look around, tap the floor to walk there (arrow keys or W A S D on a laptop), pick a room from the list or tap the small plan. **Outside** shows the whole home from above (tap a room to walk into it), **Tour** walks through every room in turn with a slow look around, and **Evening** switches to warm ceiling light. Rooms are placed as on the floor plan when the spaces are marked on it (Brief & site); otherwise the spaces stand side by side. Each space shows its applied theme or a plain studio look, with its laminate, handles and unit count. It shows the brand, the project name, and WhatsApp, call and email buttons from the billing entity; never prices, costs or customer details. **Download** or **Share…** gives one HTML file (about 1–4 MB) for WhatsApp or email; **Publish online** puts it at its own private link with a QR code (New link and Switch off as for the customer page), and the customer page then shows "Open the 3D walkthrough" on its Design tab.

Also since the first 6.0 files: the customer page is made per customer (Projects › Customer pages), and "View in your room" on an iPhone always uses Quick Look (open the online link in Safari; a page opened as a file from WhatsApp or Files cannot start AR, and the page now says so and shows the 3D view instead).

## New in 6.0: Customer page, AR preview and Vastu check (11 Nov 2026)

**Customer page** (Projects › **Customer pages**, or project › Customer page). One page per **customer**, covering all their projects: make it from the Projects list without opening a project (search by name, phone or project code), or from any of their projects. Projects belong to the same customer when the customer's phone matches (last 10 digits), else when the name matches. On the phone the customer picks the project at the top of the page, and Home lists all their projects with stage and amount due. For each project the page has, with no sign-in for now: the stage and what is next, the payment schedule with paid and due amounts, bank and UPI details, tax invoices and receipts, the quotation PDF, the approved 2D drawings, the chosen site photos, the snag list, and the design with a 3D view and "View in your room". It never carries costs, margins, factory or purchase data.
- **Download** (or **Share…** on a phone) gives one HTML file to send on WhatsApp or email; it opens in the phone's browser. Without the team server, the customer's approval, payment screenshot and problem reports go back to you on WhatsApp; record an approval on Approve & release with the method "Customer page".
- **Publish online** (once the team server is live) puts it at a private link with a QR code and a WhatsApp button. Then the customer's approval is recorded and the revision frozen automatically (and logged in the audit trail; the stage still moves only when your team does the next steps), problems go into the snag list with their photo, and payment screenshots and messages are listed on the tab for Accounts. "New link" stops the old link; "Switch off" stops it altogether.
- Masters › Company & GST has a new **UPI ID** per billing entity (it can also be set per project).

**AR preview.** "View in AR" on the Design canvas and "View in your room" on the customer page place the units at true size in a real room: iPhone and iPad through Quick Look (USDZ), Android through Google's Scene Viewer (GLB, from the online page) or Chrome's own AR. On a laptop the button shows a QR code to the customer page and lets you download the GLB and USDZ files.

**Vastu check** (project › Vastu). Common North Indian Vaastu Shastra rules: kitchen south-east, master bedroom south-west, pooja north-east, bed head south or east, cooking facing east, no toilet in the north-east, wardrobes on south or west walls (plus sink, mandir wall, study table and mirrors). Set north on the floor plan (Brief & site › Place spaces on the plan, or the Vastu tab); rooms not in the design, such as toilets, the main door and the staircase, can be drawn on the plan in the Vastu tab. Without a plan, pick which way each room's wall A faces. You get a score out of 100, a short reason and suggestion for each point, "Customer accepts" for points the customer is happy with, and a PDF report. Warnings only, never a block; switch it off per project for customers who don't follow Vastu. Design shows which way the walls face.

## New in 5.5: Team server and review fixes (11 Nov 2026)

**One shared copy for the whole team.** Until now each browser kept its own data. A **team server** (Cloudflare Workers + D1, in the `server` folder; set-up steps in `server/README.md`) now holds one copy of every project, master and setting.
- **Data › Team server › Connect**: the first super-admin uploads their browser's data. Everyone else presses **Join a team server…** on the sign-in screen and picks their name.
- **Sign-in is checked on the server.** Everything except signing in needs a sign-in and the team key. Five wrong PINs lock sign-in for a minute. Only super-admins can change accounts, and only a project's creator or a super-admin can delete it.
- **Works offline.** Changes wait on the device and are sent when the connection is back. The header shows "Team server · up to date" or "Offline · N change(s) waiting".
- **Shared too.** Changes by others arrive every few seconds. Two people editing different fields of one project both keep their changes. The audit trail and cut-list results are shared through the server.

**Fixes from the 10 Nov review**
- **Cut-list.** The last optimiser run is saved with the project (and on the team server), so a reload or another device shows the same sheets the saw is cutting. Re-optimising after sheets are marked cut asks first. One project's result no longer shows on another.
- **Machine files and the build number.** Machine files are stamped with the real build, 5.5; they used to say 5.1. The build is shown in the Data dialog.
- **Projects list.** The stage is never behind what has happened. AG/26-27/0003 showed "1 · Discover" while it was at Design & Price.
- **Dashboard.** Open enquiries are valued at their current quote, not the customer's budget (₹5.4 L, not ₹15 L, for 0003). *Include sample history* starts off once there are real projects; it stays on while only the examples exist.
- **Crew schedule.** Bookings and the booking form warn when the project's panels aren't packed yet ("Factory: 150 of 150 panels not packed yet") or its work order isn't scheduled. The week calendar marks those bookings with ⚠.
- **Who sees money.** The Accounts page and the Dashboard › Accounts tab are for Accounts, the finance and business heads, and super-admins. *Show internal cost* on the quote and Masters › Margins are for those plus Sales. Design, Factory, Purchase and Operations no longer see company P&L or margins.
- **Feedback** is a button in the header and no longer covers amounts.
- **Quote.** A warning appears when *Themed render page per space* is ticked but no theme is chosen. *Issue quotation PDF* shows "Making the PDF…" while it works.
- **Design.** Many "custom size; factory to confirm" notes become one line that opens to the list.
- **Additional requirements** is always a tab, with a link to Brief & site when nothing is ticked yet.
- **New project** first asks for the customer, phone and area, so a stray click no longer leaves an empty project.
- **Add a person** has the Business head and Finance head ticks.
- **Phones and tablets.** The menu scrolls instead of pushing the page sideways (every page used to scroll sideways on a phone). Stage names fit on an iPad, the project code stays on one line, and the open tab scrolls into view.
- **Offline.** The ten reference 3D models are stored for offline use.

## New in 5.4: Reference furniture, décor, people and vehicles (10 Nov 2026)
- **Design → left panel → Reference** (next to Products): ten categories (Sofas, Tables, Chairs, Beds, Décor, Lighting, Plants, People, Vehicles, Outdoor) with about 55 items. Press an item to place it in the middle of the current space; wall items (TV, art, mirror, wall lights) go on wall C and pendants hang from the ceiling.
- **Reference only.** These items are never made or priced: they stay out of the BOM, cut list, labels, quote, machine files, drawings and the SketchUp / 3D exports. They are saved with the design so the next person sees the same layout. Turn them off with the **Reference items** chip above the 3D view.
- **Move**: drag an item in the 3D or Plan view. **Edit** it under *In this space*: swap the model, position from walls D and A, height above the floor, turn by 15° or 90°, width / depth / height (keep proportions on by default), duplicate or delete. The Delete key also removes a selected item.
- **Models**: ten are real 3D models (two sofas, two accent chairs, a pouf, glass vases, three lamps and a potted plant) from the Khronos glTF Sample Assets under CC0 / CC BY 4.0, reduced to about 4 MB in total and loaded only when used; credits in `assets/ref/CREDITS.txt` and under *Model credits* in the panel. The rest are simple shapes drawn by the planner.
- **Import your own**: *Import your own model* takes .glb / .gltf (best), .dae (SketchUp: File › Export › 3D Model › COLLADA) or .obj, up to 30 MB. OBJ files in mm or cm are scaled to metres. Imported models are kept in that browser; on another device the design shows a stand-in of the same category. SketchUp .skp files cannot be opened in a browser.

## New in 5.3: Crew schedule (10 Nov 2026)

A new **Operations › Crew schedule** tab for the plant team and the installation crews. A new **Operations** department (Masters › Users & roles) runs it; every other team can see it but not change it.

- **People & crews.** One list of people: name, phone, plant or installation, stations or site skills, own staff or contractor, daily rate. It replaces the operator list in Station work queue › Setup: plant people's ticked stations decide their queues in Operator tasks, and their names are offered on the Production scan station. Installation crews are a lead plus members, paid by day rate or per job. Shifts (General 9:00 to 18:00, an optional second shift), working days a week, modules per crew-day, base city and travel days for outstation sites are set here.
- **Plant roster.** A weekly grid of each person's station and shift, with Copy last week. Below it, the machine work planned for each day (from the Station work queue) against the hours of the people rostered at that station, after absences, with a warning when the crew can't cover it.
- **Installation.** Approved projects with no crew booked, with module count and crew-days (8 modules a crew-day by default). Book a crew from the delivery date; outstation sites (the address doesn't mention the base city) get a travel day first. Bookings have a printable job sheet (site, contact, access, crew, days, module checklist, open snags, signatures). Snag and service visits come from each project's Install & close tab, where "Assigned to" is now a pick from the crews.
- **Clashes and leave.** A person can do one thing a day: a booking or roster entry that would double-book someone is refused. Planned leave (entered in Attendance) only warns.
- **Attendance.** Present, half day, absent or leave for each person each day, a month summary with wages at day rate, and an Excel export.
- **Week calendar.** Crews and people for a week, with clashes in red, and a printable week roster.
- **Cost.** Accounts › Profit & loss › Project P&L has a Site crew column: day-rate members × days on site from attendance (an unmarked past day counts as worked, marked est.), or the quote's installation amount for a per-job crew once the booking is marked Done.
- Sample data: 7 plant people, 6 installers in two crews (Crew A on day rate, a per-job contract crew), rosters for the weeks of 2 and 9 Nov 2026, attendance, and bookings for the two example projects.

## New in 5.2: Accounts (10 Nov 2026)

A new **Accounts** page in the top menu, working from the planner's own records.

- **Receipts & invoices.** Record each customer payment against a payment milestone (part payments, mode, UTR or cheque number, TDS deducted by the customer). Each payment gets a numbered receipt PDF: a receipt voucher when it comes before the milestone's tax invoice (an advance), a payment receipt after. Accounts raises a GST tax invoice per milestone (PDF). Numbers run per GSTIN per financial year: RV/26-27/0001 and INV/26-27/0001. A milestone turns Received on the project once its receipts cover it. The same table is on each project's Approve & release tab.
- **GST returns** per GSTIN per month: GSTR-1 (B2B, B2C large, B2C others, HSN summary B2B and B2C, documents issued, advances when "Pay GST on advances" is ticked) and GSTR-3B (outward supplies, inter-state supplies to unregistered persons, input credit from supplier bills and expenses, set-off and cash payable), each as Excel and as JSON for the GST portal. **GSTR-2B check**: upload the GSTR-2B Excel from the portal to match it with supplier bills and expenses; GSTR-3B can take input credit only from what appears in 2B.
- **Expenses**: salaries, rent, power, transport and other overheads, with supplier GSTIN, GST and input credit, optionally tagged to a project.
- **Profit & loss** for a month, quarter or financial year, with a month-by-month chart, and a profit and loss for each project to date. Revenue is counted when invoiced (before GST); material is counted as used on projects (store issues at purchase rate, or the approved quote's material cost, marked as an estimate, when a project has no store issues). Excel and PDF.
- Who can do what: Accounts and the finance head do everything; the project's owner and team can record payments on their project. Dashboard › Accounts now shows real invoices, GST payable and the monthly P&L.
- Sample data: receipts, invoices and expenses for the two example projects, GSTINs on the sample vendors, and a sample GSTR-2B file (samples-v5.2 in the project files) for October 2026.

## New in 5.1: Purchase and procurement (30 Oct 2026)

Everything is on the **Operations** page, in two new tabs: **Purchase** and **Vendors**. Material status, ETA and PO numbers are no longer typed by hand.

- **Vendors**: name, GSTIN, state, PAN, Udyam (MSME) number, contact, payment terms in days, TDS section and rate, bank details, and a price list per material (rate and lead days). The state decides CGST + SGST or IGST on bills; the price list fills in PO rates and picks the cheapest vendor.
- **Purchase requests**: on a released project, Production › Materials shows each line's **Reserved** and **Short** quantity. Short = needed less in stock, reserved for the project, free in the store, already requested and already ordered. **Raise purchase request** raises one request for all the short lines. Requests can also be raised by hand for stock or consumables (Purchase › Requests).
- **Purchase orders**: Purchase ticks open request lines and presses **Make purchase orders**: one draft PO per vendor, with lines from several projects kept apart. Approval: Purchase submits → a **business head** verifies → a **finance head** approves. Either can send it back with a reason. Whoever raised the PO cannot verify or approve it (a super-admin can do everything). Tick the heads in Masters › Users & roles. Each PO prints as a PDF.
- **Goods receipts (GRN)**: receive an approved PO in parts. Rejected quantity is logged in Operations › Quality & defects › Supplier defects and stays due on the PO. Accepted quantity more than 5% over the PO line is blocked unless a business or finance head ticks **Allow over 5%** on the line. Accepted goods go into Store & bins and are **reserved for the project** on the PO line until Production › Materials issues them. Store & bins shows Reserved and Free columns.
- **Supplier bills**: pick the PO; the accepted and not-yet-billed quantities are filled in. Type the supplier's invoice. Quantity and rate are matched with the PO and GRNs within 2%; a mismatch (or freight not on the PO) **holds the bill for Accounts**, who release it with a reason or reject it. GST splits by the vendor's state; TDS is worked out on the value before GST from the vendor's section (194Q, 194C, 194J and others, rate editable).
- **Payments, payables and TDS**: record payments (NEFT, RTGS, UPI, cheque and others) against a matched or released bill. Payables by vendor with ageing, MSME flag, and a TDS register (CSV for the TDS return).
- **Who can do what**: anyone signed in can raise a request; Purchase & stores runs POs and GRNs and the vendor master; Accounts (and the finance head) run bills and payments. Every change is in the audit trail under the area **Purchase**.
- **Dashboard**: Purchase now shows approved POs from the planner (on-time delivery from GRN dates), and Accounts shows supplier bills due.
- **Sample data**: four sample vendors and a full purchase history for the Sarjapur example (AG/26-27/0002): POs at every stage (sent back, waiting for the business head, waiting for the finance head, part received, received), GRNs with a rejected sheet, a held bill, an overdue bill, part payments and TDS. Browsers that already have data get it once, if they have no purchase records yet.

## New in 5.0: Sign-in, roles and audit trail (30 Oct 2026)

**Sign-in.** Everyone signs in with their name and a 4 to 6 digit PIN. The first person on a browser sets up sign-in and becomes the **super-admin**. The super-admin adds people in **Masters › Users & roles**, ticks their departments (Sales, Design, Factory, Purchase & stores, Accounts, Marketing), sets or resets PINs, and switches people off. Anyone can change their own PIN or sign out from the name button in the header. A device stays signed in until Sign out. Five wrong PINs lock sign-in for 30 seconds.

**Who can change what.**
- Super-admin: everything, including Company & GST, Branding, users, backup restore and reset.
- Everyone else: the masters of their own department (Purchase & stores: Material master, Hardware, Store & bins; Accounts: Manufacturing cost, Margins, Services, Additional charges; Factory: Construction, Station work queue, Offcut store, Quality; Marketing: Marketing), and the projects they created or are on the team of.
- Factory can record production on every project (scans, work order, materials, delivery, install, snags, defects).
- Anyone signed in can start a project; they become its owner. Only the owner or a super-admin can delete a project or change its team (project › **History** › Who can change this project).
- Projects that came from earlier builds or the samples have no owner yet: a super-admin sets the owner or team.

**Audit trail.** Every saved change is recorded with who, their role, when, the area, and each field's old and new value: masters, prices and margins, quotes, approvals and frozen revisions, designs, payments, production scans, quality records, users and sign-ins. Find it in **Masters › Audit trail** (filters for dates, person, area, department, project and a search; Excel and PDF export) and in each project's **History** tab. Each person sees the changes in their own department(s) plus their own; a super-admin sees everything.
- Entries are kept for good. Nobody can edit or delete them in the app.
- Each entry is sealed with a hash of the one before it. **Verify** checks the whole chain and names the first entry that was changed outside the app.
- The trail is stored in this browser (IndexedDB), next to the data. Until the app runs on a server, sign-in and the trail protect against mistakes, not against someone who controls the browser.

## New in 4.3: Station work queue (30 Oct 2026)

Operations › **Station work queue** covers every scheduled work order that is not closed and works from the label scans. Operators pick work from the queues, and whoever scans a label (the Operator field on the Production scan station) is counted as the one who did it.

- **Station queue**: panels waiting now and work still to come at each machine (cold press, beam saw, auto and manual edge banders, NC boring, assembly, QC, packing), by order in due-date order, with rework (QC failed) flagged and packed panels ready to dispatch. The saw queue is split by board. Edges shorter than 150 mm or parts narrower than 70 mm go to the MEB-305.
- **Operator tasks**: all operators for a day (panels scanned, work done in hours, first and last scan), or one operator's done list and the next jobs from the queues at their stations, with a printable task sheet (PDF).
- **Machine capacity**: queued hours against hours available over the next 2 weeks, status (idle, spare, busy, overloaded), the day each machine clears its queue, a day-by-day load grid and the orders that would finish late at a station.
- **Daily plan**: run order for today and the next working day per machine, filled up to its hours, with a printable plan (PDF).
- **Setup**: per machine in use, shifts (default 1), hours per shift (8), days per week (6, Monday to Saturday) and cost per hour (₹600). Machine time = Manufacturing cost rate ÷ cost per hour (₹25 per cut panel at ₹600 an hour = 2.5 min) unless a time per unit is typed. Operators with the stations they run.

## New in 4.2: Operations page, and leads to quotes to customers (30 Oct 2026)

- **Operations** is a new page in the top bar, between Marketing and Masters. It holds the factory tabs that used to sit in Masters: **Offcut store, Store & bins, Construction, Factory reports and Quality & defects**. Nothing about them changed except where they live; Masters keeps the company-wide settings (company, branding, materials, manufacturing cost, hardware, margins, services, charges, AI rendering).
- **Marketing › Leads › Create quote**: a lead with no project gets a Create quote button. It creates a project straight away with its own project ID (AG/yy-yy/nnnn), filled in from the lead (name, phone, email, city, product, budget band, source and campaign), links the lead to it and opens the project's Quote tab.
- **Convert to customer**: once the customer approval is recorded for a quote revision in that project (Approve & release), the lead shows Convert to customer. Converting marks the lead Won and as a customer, fills any blank customer details on the project and logs it there. The Stage filter has "Quote accepted, not yet customers" and "Customers".
- With **Include sample history** ticked, the Leads tab also lists the sample leads (marked Sample, read-only), with sample project codes on quoted leads and the won ones shown as customers.

## New in 4.1: defect log, rework cost and quality report (29 Oct 2026)
- **QC failure at the scan station**: besides the 16 failure types and comment, record the root cause (cutting, edge banding, CNC drilling, pressing, assembly, handling, transport, supplier material, design, site, customer use, other), severity (minor, major, critical), outcome (repair or remake; "Auto" picks remake for scratch, damage, dent, bend, wrong drilling, wrong size, material defect, laminate damage, shade mismatch and delamination) and a photo from the tablet camera.
- **Rework cost from factory costs**, worked out automatically and not editable. A remake costs the board, laminate faces and edge band at the material rates, plus cutting, CNC drilling, edge banding labour and laminate pressing. A repair costs only the steps redone: re-banding for edge faults, re-drilling for a drill miss, a re-fit for a hardware fault. Factory overhead is added on top. All rates come from Masters › Manufacturing cost and the material master; hover a cost to see the breakdown.
- **Production › Rework log**: every QC failure with time, panel, types, cause, severity, outcome, cost, photo and status. A QC pass (or any later scan) closes it. Remake list (CSV) and Print remake labels for recutting. Defect log CSV for the project.
- **Scan history** now keeps the last 200 entries per panel (was 20).
- **Install & close › Snag list**: type, root cause, severity, action (fix at site, replace a panel from the factory, no cost to us), assignee, due date, cost and photo. Cost = installation rate per panel plus overhead, plus the panel remake cost when a panel is replaced. The snag sheet PDF shows the type.
- **Install & close › Service and warranty complaints**: complaints after handover, also after closing, with type, cause, severity, warranty (to check, yes, chargeable), action, cost, assignee, visit date, status (open, visit scheduled, resolved, closed) and photo. Chargeable visits count as zero cost to us.
- **Operations › Quality & defects**: quality report for a period across all projects (QC inspections, rejections, reject rate, factory rework cost, remakes and repairs, snags, complaints, total cost of quality; tables by failure type, root cause, severity, snag type and project; defect log CSV for all projects) and the **supplier defect log** (supplier, material SKU, quantity, invoice or lot, project, defect, action, value = quantity × material rate, status, photo, CSV).
- **Shop-floor dashboard** adds rework cost, remakes, and rework by root cause and severity. **Dashboard › Production** adds a cost of quality tile and a "Cost of quality by root cause" chart.
- Photos are reduced to about 720 px before saving, because everything in this test build lives in the browser's storage.

## New in 4.0: prices in other currencies, converted to INR

- Masters › Material master › Currencies and exchange rates: USD, EUR, GBP, AED, CNY and SGD are listed, and you can add more with their three-letter code. For each currency, type the rupee value of one unit, the date you set it, and an optional landed cost % for customs duty, freight and clearing (0 by default).
- Each item in the material master has a Currency and a Price in currency. For an item priced in another currency, its ₹ rate is price × exchange rate × (1 + landed cost %). Quotes, BOMs, costing and purchase lists always use that ₹ rate. Changing an exchange rate re-prices every item in that currency.
- Until its currency has a rate, an item is tagged "Convert to INR" and keeps its current ₹ rate. Designs that use such an item show a warning.
- The material master and the Production materials list have a currency filter: all currencies, INR only, one currency, or "Convert to INR" for the items still waiting for a rate.
- Add material and Bulk edit can set the currency. The Excel export and import carry Currency, Price in currency and Convert to INR columns.

### 4.0: Marketing panel (social and ad accounts, ad leads, marketing dashboard)

- A new Marketing page in the top bar, with four tabs: Dashboard, Leads, Expenses and Connections.
- Connections: Instagram, Facebook / Meta Ads, LinkedIn, Pinterest, Google Ads, YouTube and WhatsApp / website forms. For each, record the account or page name, handle, ad account ID and monthly budget, then import its lead export and its spend report (CSV or Excel). Columns are recognised by name, so the platforms' own exports import as they are; a "Where to export" note on each card says where to find them. Re-importing the same leads is ignored, and any import can be removed from the import history.
- Leads: every imported or synced lead, with its executive, first-contact date and time, stage (New, Contacted, Qualified, Site visit, Quoted, Won, Lost) and the date it changed, a qualified mark, lost reason, product (scope), segment (Residential, Commercial, Villa), budget band and won value. A lead is matched to a planner project by phone or email and moves on with it (site visit, quote, order); product, segment and band come from the project until changed. Qualified means marked qualified, or reached a site visit or later.
- Expenses: agency fee, ad spends (only spend not already imported), tools, shoots, sales team and other costs, by date, optionally tagged to a platform. Open to everyone for now; login-based access can follow when a server is added. They count in CAC and ROI.
- Ad leads go to the CRM: a matched lead sets its project's lead source, executive and (if marked lost) lost reason; an unmatched lead becomes a CRM enquiry (tagged "Ad lead") with its stage, executive, product and lost reason.
- Dashboard filters: period, lead source, product, executive, segment and lost reason. Product, executive, segment and lost reason filter leads only, so cost measures are blank while they are on.
- Dashboard measures: ad spend and % of budget, other marketing costs, leads, cost per lead, clicks, CTR and CPC; lead-to-opportunity rate, lead-to-customer rate, quoted, lead drop-off rate; lead response time (average, median, % within 1 hour), sales cycle length, lead velocity rate (qualified leads, last full month against the month before), lead aging; revenue won and ROAS, average lead value (revenue ÷ won), revenue per lead, ROI ((revenue − all costs) ÷ all costs), CAC (all costs ÷ won, and ad spend only); delay rate (late orders ÷ orders due by now) and repeat customers % (customers with more than one order).
- Dashboard charts and tables: lead funnel; drop-off by stage (reached, moved on, lost there, open there); lost lead reasons; lead aging by stage and the oldest open leads; share of spend by platform; ROI by channel; spend and other costs against budget by month; leads, qualified and won by month; conversion by month; lead velocity rate by month; delay rate and repeat customers by month; budget against actual this month; parameter mix (any two measures against each other, across platforms, campaigns, executives, products, segments or budget bands, bubble size = leads); tables by platform, executive, product, segment, budget band, campaign and month; late orders.
- Sample history (Nov 2025 to Oct 2026, with sample executives, stages, lost reasons and expenses) shows until real data is imported, under the same "Include sample history" switch as the Business dashboard.
- Live sync needs a server: the planner itself cannot sign in to these platforms. Leads synced by a server later go through the same intake (window.AGAM_MKT_INGEST(platform, leads) with date, at, campaign, form, name, phone, email, city, exec), so they reach the Leads tab and the CRM the same way as imported leads.

## New in 3.9: bi-fold fittings, pull-out hook rack, 550 mm runners

- Bi-fold lift-up for wall units: Design › Layout › Customise › Lift-up fitting › Bi-fold (two fronts). The unit gets two fronts folding upward, 4 hinges and a bi-fold lift-up fitting set (Hettich, Hafele, Ebco or Blum). A warning appears when the unit is under 480 mm high, the usual minimum for bi-fold lift-ups.
- Bi-fold wardrobe door fitting: a new accessory on every wardrobe (Hettich, Hafele, Ebco). Tick it in the unit's accessories; one set is counted for each pair of shutters.
- Pull-out hook rack for bags, belts and ties: a new accessory on every wardrobe and walk-in hanging unit (Hettich, Hafele, Ebco).
- Drawer runner length: Design › Layout › Customise › Drawer runner length › 550 mm, fixed. The unit's drawer runners and drawer box sides are 550 mm whatever the depth. A warning appears when the unit is too shallow for them.
- Prices (₹, editable in Masters › Rates): bi-fold wardrobe door set Hettich 24,860 (WingLine L Silent, Hettich India MRP), Hafele 21,000, Ebco 9,500; bi-fold lift-up Hettich 9,500, Hafele 9,800, Ebco 4,800, Blum 12,500 (Aventos HF, from Blum's published list); pull-out hook rack Hettich 2,800, Hafele 3,100, Ebco 1,650. Prices without a source are typical market estimates. Blum makes no wardrobe folding door or hook rack, so those two have no Blum option.
- The Anantha example is unchanged.

## New in 3.8: Anantha Phase II example (quotation Q-54199-004, order 21548)

The example AG/26-27/0003 is rebuilt as in the Phase II files: 40 units, the quotation's unit names and prices, and the factory's frame lofts.

- Design › Layout › Customise › Quoted price (₹, fixed): a unit with a quoted price uses it in the quote instead of the costed price. The quote marks it "quoted". Leave it blank to price from materials and processing.
- Quote › Commercial terms › Installation, one amount (₹): one installation or carpenter charge for the whole project, instead of installation per unit. The example uses ₹78,000 (carpenter charge), transport ₹15,000, and deep cleaning ₹10,000 as an additional service.
- Frame lofts the factory way: one loft per room with a visible top fascia, end fillers and shutters sized to line up with the units below, plus loose 2400 × 100 frame pattas.
- Build-your-own units can set their number of shutters (for example one shutter on a 650 mm dresser box, two on the living room suspended cabinet).
- Unticking the wardrobe lock on a unit (for example a dresser box) leaves its lock out even when locks are one per wardrobe.
- Order quantities: whole sheets by default, as order 21548 was bought. With "half-used last sheet counts as half" chosen in Operations › Construction, a half sheet is counted only when the Offcut store holds an available offcut of that material at least a half sheet in size (1220 × 1220 or 2440 × 610); otherwise the whole sheet is ordered.
- Cut-list fix: a grain-locked part too wide for the sheet with its grain along the sheet is no longer left out silently. It is placed across the grain and named in a warning on the Cut-list page, in the cutting layouts PDF (last page) and in the placements CSV (Grain column). Parts larger than a sheet in both directions are listed as NOT PLACED in the PDF and CSV too. Loft front-top panels now have their grain along their length, so they cut normally.
- In the example: the kids wardrobe without shutters has 5 shelves and no lock, the kids build-your-own cabinet has 5 shelves, the master lofts have knobs, the living room units have no handles (push-to-open), and the quote terms and 50 / 50 payment milestones follow the quotation.

## New in 3.7: factory method settings from order 21780

Operations › Construction › Factory method has new settings. The first six also appear in each space's factory method settings.

- Board for visible carcass panels: visible end panels with a decor face are made on the shutter board (HDHMR) by default, instead of pressing decor onto the BWP or MR carcass board.
- Hinges per shutter by height: an editable table, by default up to 800 mm 2 hinges, 1100 mm 3, 2000 mm 4, taller 5. It also sets the hinge cups in the drilling files.
- Dowels per minifix (default 1.5), wardrobe shutter lock (one per wardrobe, one per shutter, or only where the Lock accessory is ticked), cranked latches per pair of wardrobe shutters (default 2), and a multipurpose lock with knob on each internal drawer. New hardware items: cranked latch 150 mm and multipurpose square lock.
- Order quantities for boards and laminates (whole factory): from the optimised layouts (default), from the layouts counting a half-used last sheet as half, or the 85% estimate.
- Drilling programs (whole factory): one program per panel (default) or one per group of identical panels. Minifix cams go in a separate top-face program (P###T.mpr) because the RAPID DRILL-612NH drills one face per pass. Vertical panels in wardrobes are now drilled, with holes on both faces where needed.
- Saw and offcuts (whole factory): saw kerf, edge trim on the ends, edge trim on the long edges, and the smallest offcut worth keeping (was fixed at 300 mm). These are the same values as Cut-list › Cutting settings.
- Design › Layout › Customise: a unit with two or more fronts can give each shutter or drawer front its own colour, for example two drawer fronts in Pink Salt on an Ash Rose chest. The BOM, cut-list, pre-laminated boards and 3D view follow it.
- The built-in example AG/26-27/0003 now has Pink Salt on the top and middle-bottom drawer fronts of the kids chest.

## New in 3.6: a third example project

- New built-in example "Example: Mr. Ananthakrishnan, West Mambalam (sample data)" (AG/26-27/0003): a living room TV wall, master bedroom, kids bedroom and vanity, 44 units, built with the factory method (16 mm core, pre-laminated boards, grooved backs, edge band on all 4 sides). It is a real factory order (order 21780).
- Browsers that already have data get this example once. If you delete it, it stays deleted. Data › Reset brings back all three examples.
- New shutter shades from that order: Natal Walnut 14016, Gajamudra 85106, Ash Rose 22174 and Pink Salt 22104.

## New in 3.5: drawer boxes and skirting

- Factory method with "Drawer box sides: Carcass board": drawer sides, fronts, backs and bottoms now use the carcass board grade and brand (for example BWP ply) instead of the separate drawer board. The material summary no longer orders drawer boards you won't use. Design › Materials shows which board the drawer box uses.
- Skirting, plinths and plinth fronts now have a liner on the back, so they are balanced and don't bow. They are now 17.8 mm finished in the factory method, the same as shutters.

## New in 3.4: materials table

- Production › Materials: changing a status, stock, ETA or PO no. keeps you on the same line; the page and the table no longer jump to the top. (Every page now keeps its scroll position when it redraws.)
- Filter bar above the table: search SKU or description, status (not available yet, to order, ordered, received, in stock) and category, with a Clear filters button and a "Showing x of y lines" count. Filters stay while you edit.

## New in 3.3: fixes from the QA pass

- Design unit table: edits made by tabbing or tapping from one field to the next (height, depth, gap) are no longer lost.
- Two browser tabs open on the planner no longer overwrite each other's saves.
- When browser storage is full or blocked, a red bar says changes are not being saved (before, work was lost silently on reload).
- CSV exports: text starting with = + - @ is written as text, so it cannot run as a formula in Excel.
- Size limits: rooms up to 20000 x 20000 x 6000 mm; unit height and depth up to 6000 mm; a gap cannot exceed the wall.
- Accessibility: project rows open with the keyboard (Tab, then Enter), stronger contrast for faint text, scrollable tables reachable by keyboard, page landmarks and heading, larger touch targets for the logo and Feedback button.

## New in 3.2: drilling drawings

Cut-list › Machine files › **Drilling drawings (PDF)** saves one page per boring program. The machine files ZIP also carries them in NCBoring_RAPID-DRILL-612NH/drawings/ as P###B.jpg (same names as the .mpr programs), SVG copies, and Drilling_drawings_all.pdf. Each drawing shows the panel with Face B up, every hole coloured by tool (A, B, … by diameter x depth), overall size, the Y chain on the left, an end view with edge-hole heights, and an edge view with the X of every hole. Turn it off with the "Drilling drawings per program" tick.

## New in 3.1: factory construction method and the missing products
Masters › **Construction** chooses how new spaces are built. The default stays the **current method** (18 mm finished boards, front-edge banding, back nailed on). The **factory method** builds the way the factory's other planning software does:
- Finished thickness = board core + laminate on each face (16 mm core: 17.6 mm carcass, 17.8 mm shutters, 18 mm with decor on both faces, 7.6 mm backs). All internal sizes use finished thickness.
- Edge banding on all 4 sides (1.0 mm carcass, 2.0 mm shutters and visible panels), or visible edges, or front edge only.
- Grooved backs with full-depth sides, a service void behind, back and middle pattas for wall fixing, and a raised bottom with plinth front on tall units.
- Pre-laminated boards: laminate pressed on full sheets, nested per board and face combination; each board sheet uses one laminate sheet per face.
- 8×40 dowels, L-clamps and cabinet connectors in the hardware list.
Each space can be switched on its Design › Materials tab. Designs made before 3.1 keep their method, and frozen revisions never change.

Also new:
- **Cut size** (finished size less edge band) on the Excel cut list, panel labels and machine files; labels also show the top and bottom laminate.
- **Products for any space**: vertical filler, skirting, end panel, loft ledge, decor panels with horizontal or vertical grain, back panelling on a batten frame, frame loft and tall frame with shutters, base ledge (dummy box), and build-your-own cabinets (floor and wall) with a section editor in the unit's Customise row.
- **Wardrobe interiors**: tall units can switch to split interiors (hanging, shelves, internal drawers) with vertical panels, in the unit's Customise row.
- **Shutter list** (Cut-list › Shutter list CSV, and a Shutters sheet in the Excel BOM) for shutters made in-house or outsourced.
- **woodWOP .mpr drilling programs** in the machine files ZIP (NC boring folder › programs_woodWOP).
- Cut-list counts half-sheet leftovers, and keeps horizontal grain on width-grain panels.
- Ebco hardware at market rates (soft-close hinge ₹73, telescopic channels about ₹610–730), locks from Masters › Hardware settings (brand and type), and accessory brands per kitchen or wardrobe space.

## New in 3.0: business dashboard
- A **Dashboard** button sits between Projects and Masters. It has five tabs: **CRM**, **Sales**, **Production**, **Purchase** and **Accounts**, each with headline figures, charts and a searchable, sortable table.
- It reads the planner's own projects. Each project counts as an enquiry (approved is Won, any revision is Quoted, measured spaces is Site visit). Approved quotations become orders (value before GST, margin from the frozen cost). Released projects become jobs, with the stage taken from panel scans, board utilisation from the cut-list and QC rejects from QC-fail scans. Payment milestones become customer invoices: the advance is billed on approval, and the others when they are marked received.
- **Include sample history** (on by default) adds a made-up year of history (Nov 2025 to 18 Oct 2026) from `data/dash-sample.js` so the charts have something to show. Turn it off once real projects build up. Every table row says whether it came from the Planner or the Sample.
- Purchase orders, supplier bills, cash, GST and P&L are not kept in the planner yet, so those figures come from the sample only. Sales targets are placeholders.
- Planner rows in the tables open the project when clicked.

## New in 2.9: additional requirements, additional charges, hardware settings, margins
- **Brief & site → Additional requirements (optional)**: tick any of 22 service categories (Civil, Cleaning, Decor, Doors, Painting, False ceiling, Flooring, Plumbing and more). An **Additional requirements** tab then opens before Quote.
- On that tab, enter a quantity for each item the customer needs (rates come from Masters → Services and can be changed per project), or add custom lines. These go on a separate **Additional services estimate (PDF)** with GST. They are not in the furniture quote total; the Quote tab shows the estimate as its own card and the quotation PDF notes that services are quoted separately.
- **Install & close → Additional charges** opens once every payment milestone is received. Add charges from Masters (mandatory ones are added automatically), apply a discount up to each charge's maximum, issue an **Additional charges invoice (PDF)** and mark it received. Closing the project waits until it is received; the handover pack lists them.
- **Masters → Hardware settings**: company defaults for edge band, skirting, legs, aluminium shutter, golas, lock and default accessory brand. They are printed on a **Hardware settings** sheet in every BOM; they do not yet change BOM quantities or items.
- **Masters → Margins**: a markup per component (Woodwork, Accessories, Hardware; Appliances and Worktops for later) replaces the single margin. Defaults equal the old margin, so existing prices do not change. Shows production cost, selling price, margin and the discount limit on a sample unit.
- **Masters → Services** and **Masters → Additional charges**: the price lists behind the two features above. Service rates start at 0; enter your selling rates before quoting.

## New in 2.8: SketchUp round trip
- **Design → Layout → SketchUp ⇅ → Export SketchUp package** saves one zip: the design (`.agam.json`), laminate and countertop textures, a `.dae` model and the **Agam SketchUp extension** (`.rbz`).
- **Install the extension once** (SketchUp Pro/Studio 2017 or newer, Windows or Mac): Extensions → Extension Manager → Install Extension → choose the `.rbz`.
- **Extensions → Agam Spaces Studio → Import planner design…** builds every cabinet as a named component (module ref), on a tag per space, with textured materials ready for V-Ray, Enscape or D5.
- In SketchUp you can **resize** (Scale tool), **delete**, **copy** (Move + Ctrl/Option) or **move cabinets along their wall**. Then **Extensions → Agam Spaces Studio → Export changes for the planner…**.
- Back in the planner: **SketchUp ⇅ → Import changes from SketchUp** lists every change (resized, copy added, deleted, reordered) and applies it only when you press Apply. Prices, BOM and cut-list follow. A frozen design needs a change request first.
- Material, hardware and new-product changes are still made in the planner. SketchUp Free (web) cannot run extensions; it can open the `.dae` one way.

## New in 2.7: pick products for an Essential room upgrade
- **Brief & site → Scenario templates → A. Essential room upgrade → Choose products** opens a checklist of the scenario's spaces (Kitchen, Master bedroom, Living, Foyer, Store), each with its products grouped by wall.
- Untick a whole space, or individual products (with All / None per space). The running total shows how many products and the approximate value.
- **Add selected to the design** puts only the ticked products into the Design tab, with the scenario's finishes, hardware tier and difficulty. The other scenarios still build the full design.

## New in 2.6: kitchen countertops
- **Design → Materials** for any kitchen now has a **Countertop** row: Granite (Black Galaxy, Absolute Black, Tan Brown, Kashmir White, Steel Grey), Marble (Statuario, Carrara, Makrana White, Nero Marquina, Emperador Dark), Onyx (Honey, White, Green, Pink) or Corian (Glacier White, Cameo White, Dove, Deep Nocturne), with thickness.
- The slab is drawn on every base unit in the 3D view, the theme renders and the AI render prompt.
- **For representation only:** it adds nothing to the price, quote, BOM, cut-list or machine files, and does not appear on the quote PDF. Countertops stay in the quote exclusions.

## New in 2.5: works on Windows, Mac, iPad and Android tablets
- **Install it like an app.** Once the planner is hosted on an https link (Netlify, GitHub Pages or your own server with SSL), it can be installed and then opens full screen from its own icon:
  - **iPad / iPhone:** open the link in Safari → Share button → **Add to Home Screen** → Add.
  - **Android tablet:** open the link in Chrome → the **Install app** banner, or menu ⋮ → **Install app** / **Add to Home screen**.
  - **Windows (Chrome or Edge):** the install icon at the right end of the address bar, or menu → **Apps → Install Agam Spaces Studio**. It then appears in the Start menu.
  - **Mac:** Safari → File → **Add to Dock**; or Chrome → install icon in the address bar.
  - The **⤓ Install app** button in the header shows these steps when the browser supports it.
- **Works without internet** after the first visit: the app's files are kept on the device. Projects were already saved in the browser. AI rendering and AI planning still need internet.
- **Updates:** when you publish a new build, open tablets show "A new version of the planner is ready" with a Reload button.
- **Touch:** bigger buttons, inputs and tabs on touch screens; pinch to zoom and two-finger drag on the 3D view; no accidental double-tap zoom. Text inputs use 16 px so iPad does not zoom in when typing.
- **Tablet portrait (and narrow windows):** the 3D view gets the full width. The Spaces, Room and Products panel slides in from the **☰ Spaces & products** button and closes when you add a product, tap ✕ or tap outside it.
- **Downloads on an installed iPad app** open the iPad Share sheet, so PDFs, labels and machine files can be saved to Files or sent on WhatsApp.
- Offline and install need the https link. Opening `index.html` by double-click still works on a laptop, but without install or offline caching.

## New in 2.4 — simpler Design panel

- **Left sidebar in tabs**: a space picker at the top, then Spaces, Room and Products tabs, one at a time instead of one long scroll. The tab you last used is remembered. Product cards are one compact line: width, wall, Add, Customise.
- **3D view controls tucked away**: the view opens clear, with a small toolbar (zoom − +, turn ⟲ ⟳, Reset). "More" opens the full sliders, section view and unit move controls.
- **Shorter unit table**: Ref, product, wall, width, H×D and accessories. Accessories show as "1 of 3" and open on a click. "Edit H, D, gap" brings back the height, depth, gap and start columns.
- **Materials, main choices first**: shutter colour, shutter finish, laminate texture, handles, carcass and shutter boards, hardware brand. The rest (back panel, drawer box, laminate, liner and edge band brands, hinges, runners) sits under "More options", with a one-line summary of what is set.

## New in 2.3 — more from the Naadi videos

- **Compare solutions** (Cut-list): one click runs Balanced, Little waste and Fastest side by side, with yield, offcut + wastage, board and laminate sheets, patterns, book cuts (identical sheets cut as a stack) and estimated saw time. "Use this" switches the optimiser to that goal. Balanced and Fastest are now picked by estimated saw time (35 s a cut, 60 s a sheet load), so the names match what they do.
- **Part label with drawing** (Production → Label generator → size 100 × 75 mm): the part outline with the edge band written on each banded side, face finish, grain arrow, size, board, hole count, sheet number, cabinet, customer and two QR codes.
- **Rejection with several reasons**: a QC fail now takes any number of reasons (scratch, damage, dent, bend, drill miss, chip, edge band defect, material defect and more) plus a comment. The dashboard counts each reason.
- **Part location**: the scan station's location field takes a rack, pallet or trolley. "Move scanned label here" moves a part or a whole module without changing its status, and the move is kept in the part's history.
- **Last scanned part**: after a scan, a drawing of the part (size, banded edges in red, face holes in blue, grain), its details, status, location, history, and the other parts of its cabinet.
- **Dashboard trends**: boards cut, parts cut, cutting rate (parts per hour), parts packed, boxes closed and rejection rate, plus cutting and packing trend charts (per hour for today, per day otherwise).
- **Truck loading**: each delivery challan has "Load vehicle". Scan pack labels as they go onto the truck (2/29 loaded, 27 remaining). Packs that are not on that challan, or already loaded, are refused. "Summary" prints a shipment summary with vehicle, driver, delivery address and the time each pack was loaded.
- **Factory reports** (Masters): a packing summary across every project with a work order, for today, this week, this month, the last 3 months or all time, with CSV download.
- Still not included: a live connection to the saw or other machines (Naadi's shop-floor bot), and importing a BOM from another design tool or CSV.

## New in 2.2 — shop floor (panel saw, offcuts, tracking, packing, store)

- **Panel saw station** (Cut-list page): pick a material, then work sheet by sheet. Each sheet shows its cut sequence one cut at a time (fence setting, what comes off), the parts it yields and their status. "Full screen" gives a large operator view. "Confirm sheet cut" marks its parts Cut, records the station, and moves to the next uncut sheet, so a sheet cannot be cut twice. Identical sheets show a ×N stack chip. Print labels per sheet.
- **Optimise for**: choose minimum waste (default) or minimum time (strip-guillotine patterns with fewer saw resets; on the Sarjapur sample this costs about 2 extra board sheets).
- **Offcut store** (Operations → Offcut store): offcuts kept when a sheet is confirmed are stored with size and bin. Tick "Use offcuts" on the Cut-list and the optimiser fills offcuts first, reserving them for that project; used offcuts are marked used. Offcuts can also be added, scrapped or restored by hand.
- **Scan station**: every scan now records the station, operator and optional pallet or trolley. A QC failure asks for a reason.
- **Box packing station** (Production): scan a module label to open its box (only when every panel has passed QC), then scan each panel and tick or scan its hardware. Wrong-module, duplicate and unknown labels are refused. Closing the box marks the module Packed & labelled and prints its box label.
- **Shop-floor dashboard** (Production): counts per stage, scans by station and operator, rejection reasons, pallets, and modules idle for 2+ days, with a CSV of the scan history.
- **Store & bins** (Operations → Store & bins): stock by bin with receive, issue, transfer and adjust, and a ledger (CSV). On Production, a material line not yet available shows store stock and an **Issue** button that issues from bins.
- Not included: live connection to machines (as Naadi's shop-floor bot does). Machine files are still exported and loaded by hand.

## New in 2.1 — Projects page

- **Requirements column** next to Project: the scope, number of spaces and units (for example "Full house · 18 spaces · 81 units"), with the space names underneath.
- **Replicate project** next to New project. Press it and a tick box appears before each project code. Tick a project, then press **Confirm replicate** at the end of its row. The copy gets a new project code and is named "Copy of …". It keeps the customer, brief, enquiry, design, materials, quote settings and floor plan. Revisions, approval, payments, documents, production, delivery and installation start fresh, and every space is marked for re-measuring. Press **Cancel replicate** to leave without copying.

## New in 2.0 — production: true cut optimisation and Woodtech machine files
Built from the *Production Module Roadmap* (P1 features: true cut optimisation and machine file export), for the Woodtech machines in the factory.
- **True cut optimisation.** Cut-list → *Optimise* nests every board and laminate part onto 2440 × 1220 sheets (guillotine cuts for the beam saw, MaxRects for a CNC router), keeps grain on wood shades, and replaces the flat 85% yield with the real sheet count and **wastage %** per material and per job. Each sheet drawing now shows the **edge band sides in red** and the **holes in blue**. Board cut sizes are the finished size less the edge band thickness (pre-mill allowance is a setting).
- **Sheet number on panel labels.** After optimising the approved revision, every panel label prints *SHEET n/N*, matching the beam saw files.
- **Machine files (Cut-list → Machine files → Export machine files).** One ZIP with a folder per machine and one Excel workbook:
  - *BeamSaw_RAPIDCUT-828C*: parts list (cut and finished sizes, grain, edge band T/B/L/R, sheet, boring program), cutting patterns per sheet (trims, rips, cross-cuts, recuts with the fence setting for each), a nesting DXF per sheet and one for all sheets. The same patterns serve the PS-132 sliding saw.
  - *NCBoring_RAPID-DRILL-612NH*: one drilling program per distinct panel (panels with the same size and holes share it): minifix cams, bolts and dowels, shelf-pin rows on the 32 mm system and hinge cups, with face, X, Y, Z, diameter and depth. Plus the full drilling list.
  - *EdgeBander_RAPID-EDGE-665JSKA*: banding sequence per panel and side, with band SKU, thickness and length, and metre totals.
  - *ColdPress_CP48-50-1*: pressing list of every laminated panel with Face A and B laminate, piece size and laminate sheet, grouped into press loads.
  - *Printed_worksheets*: PDFs for the manual stations: PS-132 sliding saw cutting patterns, MB-533 three-head boring worksheet, MEB-305 manual edge banding list (short edges and narrow parts the automatic bander can't feed) and the CP48/50/1 pressing list.
  - *README_OPERATOR.txt*: what each file is, the conventions (Face B up, X from the L edge, Y from the B edge), and **twelve things the operator must confirm before cutting real stock**.
  - Optional (off): CNC router G-code per sheet (ISO, Syntec, Weihong NK, Mach3; tool table, zero corner, passes, onion skin, tool change) and Biesse CIX per panel, for a future router or a Biesse partner.
- Native formats for the Woodtech controllers are not confirmed yet, so the files are CSV, Excel and DXF. Once the operator confirms what each controller imports, the column layout can be matched exactly.

## New in 1.8
- **Floor plan.** On **Brief & site → Floor plan**, upload the residence plan as a JPG, PNG or PDF (the first page is used). Press **Place spaces on the plan**, pick each space and drag a box over it on the plan. Drag a box to move it or its corner to resize it, and use ⟲ ⟳ to set which side wall A is on (the thick edge). "Keep the room's proportions" sizes the box from the room's length and width. The plan's scale is worked out from the placed rooms.
- **Design panel.** Each space shows a small key plan with that space highlighted, with a button to place or adjust it. With *Room shell* on, the plan is drawn under the room in the 3D view, lined up with where the space sits on it.
- **Themes & render.** A new *Floor plan & walkthrough* card shows the plan with each space's render inside its box (the applied theme, or the theme being browsed). *Render every space on the plan* fills them all in. Click a space on the plan to open it.
- **3D walkthrough.** Every placed space is built in 3D on top of the floor plan, with its theme's walls, floor, units and décor. *Walk* mode: arrow keys or W A S D to walk, drag to look around, Q / E to step sideways, or use the on-screen arrows on a tablet. A mini plan shows where you are; click it to jump there, or pick a space from the list. *Overview* shows the whole home from above. Walls do not block you, and doors and openings are not modelled.
- The floor plan is stored with the project's site photos in this browser and is included in backups.

### Step by step: plan a space over the floor plan
1. **Upload the plan.** Open the project, go to **Brief & site → Floor plan** and press **Upload floor plan**. Pick a JPG, PNG or PDF (only the first page of a PDF is used).
2. **Open the placing screen.** Press **Place spaces on the plan**. From the Design tab you can also press **Place on plan** (or **Adjust**) in the *Floor plan* section of the left panel.
3. **Pick the space.** Click it in the list on the left. Leave **Keep the room's proportions** ticked so the box follows the room's Length A × Width B.
4. **Draw it.** Drag on the plan from one corner of that room to the opposite corner. The box appears and the space shows **Placed**.
5. **Set wall A.** The thick edge of the box is wall A. Use **⟲ / ⟳** until it sits on the same wall as Length A in the room. Drag the box to move it, drag its small corner square to resize it, and use **− / +** to zoom.
6. **Check the scale, then repeat.** The note under the list shows the plan scale and warns if room sizes disagree with the plan by more than 35%. Place the other spaces the same way, then press **Done**.
7. **Plan the space in the Design tab.** Pick the space in the Spaces list. The key plan in the left panel shows it in red. Turn on **Room shell** above the 3D view to see the floor plan under the room, check that Length A, Width B and the wall starts match the plan, then add units with **Auto-plan room**, **Standard products** or **Customise**.
8. **See it on the plan.** On **Themes & render**, press **Render every space on the plan** to see each render in its box, click a box to open that space, and press **3D walkthrough** to walk through the home.


## New in 1.7
- The whole app is more compact: a slimmer header and tab bar, tighter cards, forms, tables and lists, and smaller gaps between sections. Text sizes are unchanged so everything stays easy to read.
- The Design workspace now fills the window below the tabs, and its spaces list is narrower, so the 3D view and the panel below it are larger.
- A drag bar between the 3D view and the Layout / Materials / Assistant panel lets you give either more room. Double-click it to reset; the arrow keys also work. Your split is remembered in this browser.
- Fixed: the Layout table on the Design tab could shrink to just its header row, hiding the units. It now always shows every unit.
- The Feedback button is smaller so it covers less of the screen.

## New in 1.6
- The five-stage strip at the top of a project is now one slim line: a numbered circle (a tick once the stage is done), the stage name, tasks done out of total, and the gate tags. A thin bar along the bottom of each stage fills as its tasks are done, and the current stage is shaded with a red underline. Hover over a stage for the full detail. Clicking a stage still opens its tab. The strip takes about half the height it did, so the panels below get more room.

## New in 1.5
- **Design → Materials → Shutter colour** is a pull-out menu. Open it to see large swatches, filter by plain or woodgrain, and browse with the slider or the ‹ › arrows. Releasing the slider applies the colour.
- **Spaces list** can be collapsed. *Collapse list* shows only the space you are working on (the choice is remembered in this browser). Each space has a ▸ arrow that opens its units, and *Expand units* opens them all. Clicking a unit selects it in the 3D view and the layout table.
- **Customise products in every space.** Each standard product has a *Customise* button: set any width, height and depth, the wall and gap, the shutter colour, laminate finish, shutter finish, handles, hinges, drawer runners and accessories, then add it. Units already placed have a *Customise* button in the Layout table too. A customised unit shows a *Customised* tag, and its changes flow into the 3D view, BOM, cut-list and quote. *Same as space* keeps following the Materials tab.

## New in 1.4
- **Brief → Customer enquiry** now records the use-case ID (suggested automatically, e.g. RES-BED-001), property type, scope, room, furniture category, budget band, city, overall dimensions, finish, hardware tier, city installation rate and quantity, and the design, production and installation status.
- **Finish schedule**: one row per application location (carcass interior, shutter exterior and interior, exposed side panel, drawer front, countertop, decorative panel) with finish (laminate, acrylic, PU paint, veneer, PET, PVC membrane, HPL, glass, mirror, metal, upholstery), surface appearance, colour or design code, thickness, substrate, edge banding, grain direction, hardware compatibility and installation requirements. **Apply to design** carries the shutter finish, colour and hardware tier into the units. The schedule prints on the quotation PDF.
- **Design difficulty** is worked out from the seven design and installation parameters (design, room geometry, furniture, hardware, services, installation and approval), not from the budget. Each parameter shows the automatic level and can be overridden, and so can the overall level.
- **Budget scenarios A to H** (₹5–7 lakh up to ₹42–50 lakh) are templates on the Brief tab. Choosing one fills the enquiry, builds the design (shown on the Design tab) and prices it, and the Quote tab shows whether the total sits inside the budget band. The product mix is sized for modular furniture only.
- Non-laminate shutter finishes now add a premium to the module price, shown on the quote line.
- **Design → Assistant** keeps the OpenAI key hidden. **Show** reveals only its first and last characters, and it hides again after 10 seconds.

## Fixes in 1.3
From the 1.2 QA test report:
- Typing in one field and clicking or tabbing to the next no longer loses what was typed. Unsaved entries (for example the challan vehicle number) also survive when the screen refreshes.
- Freeze and Issue quotation stay locked while the design has red errors (a unit past the wall, taller than the room, or clashing with a window or door). The reason is shown next to the button.
- After a freeze the Quote tab shows the frozen revision, so the quotation is issued as R1, R2… and approval can go ahead.
- Project codes are always unique: a new project takes the next free number in the financial year. Browsers holding the old duplicate sample (two projects coded AG/26-27/0001) have the later one renumbered automatically, with a note in its activity log.
- Out-of-range sizes are refused with a message instead of being kept on screen (unit sizes) or silently changed (room sizes under 600 mm).
- Overview shows the stage the project has actually reached (a released project no longer shows Stage 1 because of unticked early boxes) and shows no next actions once the project is closed.
- The final invoice balance shows ₹0 instead of ₹-0, and the handover pack lists the amount received to date.
- Every form control now has a name for screen readers, greyed-out buttons say why when you hover over them, and small buttons and tick boxes are easier to tap.

## AI renders with OpenAI (new in 1.1)
- Each tester pastes their own OpenAI API key in **Masters → AI rendering**. The key is kept only in that browser. It is never put in backups, project data or feedback exports.
- **Design → Assistant → Photo-real render**: frame the 3D view (⛶ Full screen gives the best framing), pick a theme, and press **Render photo**. OpenAI's image model (gpt-image-1 by default) turns the 3D view into a realistic photo that keeps the units and layout. Download the PNG from there.
- The same key also powers **Plan with OpenAI**, which turns a plain-words description of rooms into standard units.
- Every render is billed to the key's OpenAI account; Medium quality is the default. Image models need a verified OpenAI organisation.
- Anyone with access to that browser can use the saved key, so testers shouldn't save it on a shared computer.

## Material master: add, bulk edit, Excel (new in 1.2)
- **+ Add material** adds your own item (SKU auto-numbered as CUS-… unless you type one) with category, brand, UOM, HSN, catalogue no., lead days and rate. Custom items can be removed again.
- **Bulk edit** changes status, HSN, lead days and rate (by %, set to ₹, or back to default) for the ticked items or for everything in the current filter.
- **Export Excel / Import Excel** round-trips the master: edit the sheet and import it back. Rows match by SKU; new rows with a description are added as custom items.

## Full-screen design canvas (new in 1.1)
The **⛶ Full screen** button at the top right of the 3D canvas fills the screen with it. **✕ Close full screen** or the Esc key returns to the normal layout.

## What is different from the Claude-hosted version
- Projects are saved in each browser, not shared between people.
- The AI assistant uses each tester's own OpenAI key instead of Claude. Everything else is the same: design, themes and renders, quotations, BOM Excel, cut-lists, labels, challans and documents.
- Downloads go straight to the browser's Downloads folder.

## Settings
Edit `config.js`:
- `sendTo`: the name testers are told to send feedback to.
- `email`: optional. Adds an "email it" link next to the export button.
- `build`: the version label stored with every feedback item.

## Folder contents
| Path | What it is |
|---|---|
| `index.html` | The app |
| `js/app.js`, `js/engine.js` | Planner code and the furniture engine |
| `assets/ref/` | 5.4 reference 3D models (.glb) and `CREDITS.txt` |
| `lib/` | Three.js r147 with its glTF, COLLADA and OBJ loaders, jsPDF, SheetJS, JSZip, QR, barcode and html2canvas libraries (local copies) |
| `data/seed.js` | The sample projects and masters loaded the first time a browser opens the planner |
| `config.js` | Feedback settings |
| `img/icon.png` | Browser tab icon |
