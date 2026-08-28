# Redcat Brew Ordering System — Design Considerations

This document is the planning reference for building Redcat Brew's three-app ordering system:

1. **Customer App** — lets customers place orders themselves
2. **POS App** — lets staff (students) enter orders in person
3. **TV Display App** — shows active/upcoming orders on a screen for pickup

All three apps share **one backend**, so an order placed in the Customer App shows up instantly on the TV board and in the POS, and inventory decremented at the POS is instantly reflected everywhere else.

---

## 1. Starting Point: What the Uploaded File Already Gives Us

The uploaded `index.html` is a working single-page POS built with Tailwind CSS and a Firebase Firestore backend (project `redcat-brew`). It's a genuinely useful foundation — several ideas in it map directly onto the requirements below:

| Already in the file | Maps to requirement |
|---|---|
| "Room Wallet" prepaid balance per teacher | Customer tab / balance |
| "Punch Stamps ⭐ X/5" | Customer rewards |
| Stock Room tab with qty + low-stock red badge | Inventory tracking |
| Sales Ledger tab | Order/transaction history |
| `imgUrl` field per menu item | Product images |
| Firebase Firestore + `onSnapshot` real-time listeners | Real-time sync across all 3 apps |

Before extending it to 3 apps and the new requirements, there are five structural gaps worth fixing early rather than patching later:

1. **Everything lives in one Firestore document** (`pos_system/master_state`). Firestore documents cap at 1MB, and every listening client re-downloads the *entire* document on *any* change anywhere — meaning the TV display re-renders every time a single ingredient count changes. This will not scale cleanly to 3 always-connected apps plus growing order/ledger history. **Recommendation: move to proper top-level collections** (laid out in Section 4).
2. **No visible security rules or authentication.** As written, anyone with the page's JavaScript can write directly to the database — including balances and inventory. This is fine for a prototype but must be locked down before real money and student names are involved (Section 13).
3. **Inventory only tracks finished drinks** (e.g., "DRK01: 25 units"), not raw ingredients — so there's no way to deplete creamer or sugar independently. Needs an ingredient/recipe layer (Sections 8–9).
4. **No customization/modifier system** — items are added to the cart as flat, non-customizable SKUs.
5. **No membership/subscription concept** — only a one-time-load wallet balance exists today.

The good news: the existing Firebase project, wallet concept, stamp concept, and image-per-item pattern don't need to be thrown out — they need to be extended into a proper multi-collection schema.

---

## 2. Hosting Services to Look Into

### Frontend hosting (for the 3 apps)
- **Firebase Hosting (recommended)** — pairs directly with the Firestore project you already have, free tier is generous for a single school's traffic, supports a custom domain, and deploys with one command (`firebase deploy`). You can host all 3 apps from one Firebase project either as separate **hosting sites** (e.g. `order.redcatbrew.web.app`, `pos.redcatbrew.web.app`, `board.redcatbrew.web.app`) or as separate folders/routes on one site.
- **Alternatives**: Netlify, Vercel, or GitHub Pages. All work fine since these are pure client-side apps talking to Firebase — no server required. Netlify/Vercel add nicer preview deploys if students are working from GitHub branches; GitHub Pages is the simplest if you're already using GitHub Classroom.

### Backend / database
- **Continue with Firebase Firestore.** The free "Spark" plan (50K reads / 20K writes / 20K deletes per day, 1GiB storage) is almost certainly enough for a single school store, but keep an eye on write volume once the POS, Customer app, and TV board are *all* listening at once.
- **Firebase Cloud Functions** for anything that needs to run on a schedule or atomically on the server (membership daily reset, low-stock email digest, atomic inventory transactions — see Sections 8, 9, 11). Note: Cloud Functions require the "Blaze" pay-as-you-go plan to be enabled, even though there's a no-cost usage tier before any charge applies — this trips people up because it needs a billing account attached, even at $0 actual cost.
- **Firebase Storage** for real product/ingredient photos (Section 12).
- **Alternative worth knowing about: Supabase** — a Postgres-based backend with its own realtime subscriptions and a generous free tier, often considered easier for students to reason about (standard SQL + row-level security) than Firestore's document/rules model. Only worth switching to if you're starting from scratch; not worth a rewrite of the working Firebase code you already have.

### TV Display device
The TV app itself is just a webpage, but it needs a physical device that stays connected and keeps a browser open:
- A **Raspberry Pi running Chromium in kiosk mode** (`chromium --kiosk <url>`) is a cheap, common, reliable choice for setups exactly like this.
- Alternatives: an old laptop/Chromebook left open in kiosk mode, an Android TV box/Fire TV stick with a kiosk browser app, or a smart TV's built-in browser if it's capable enough.
- Build in resilience regardless of device: auto-reconnect if wifi drops overnight, and a scheduled full page reload every few hours as a safety net in case a WebSocket connection goes stale.

### Domain
Not essential — Firebase's free `*.web.app` subdomains work fine. If the school has a spare subdomain to offer, it's a nice touch but purely optional.

---

## 3. Core Data Model (Firestore Collections)

This is the main structural change from the current single-document design. Moving to separate top-level collections lets each app subscribe only to what it actually needs, keeps individual documents small, and allows safe atomic transactions per order.

```
products/          — menu items (drinks, bakery)
ingredients/        — raw stock: coffee, milk, creamer, sugar, cups, lids...
modifierGroups/     — reusable customization option sets
customers/          — one doc per customer (staff or student account holder)
memberships/        — active membership record per customer
orders/             — one doc per order
ledger/              — financial log: loads, purchases, refunds, redemptions
staff/               — POS staff login/profile
```

Example shapes:

```json
// products/DRK01
{
  "name": "Redcat House Iced Coffee",
  "category": "cold",
  "basePrice": 3.50,
  "imgUrl": "https://.../iced-coffee.jpg",
  "altText": "Iced coffee in a clear cup with a black lid",
  "modifierGroupIds": ["creamer", "sugar", "iceLevel"],
  "recipe": [
    { "ingredientId": "coffeeConcentrate", "qty": 12, "unit": "oz" },
    { "ingredientId": "ice", "qty": 4, "unit": "oz" },
    { "ingredientId": "cup16oz", "qty": 1, "unit": "each" },
    { "ingredientId": "lid", "qty": 1, "unit": "each" }
  ],
  "membershipEligible": true
}
```

```json
// ingredients/creamer
{
  "name": "Creamer",
  "unit": "oz",
  "qtyOnHand": 240,
  "lowStockThreshold": 40,
  "reorderAmount": 200,
  "category": "add-in"
}
```

```json
// modifierGroups/creamer
{
  "name": "Creamer",
  "selectionType": "multiple",
  "min": 0,
  "max": 3,
  "options": [
    { "id": "creamer1", "label": "+1 Creamer", "priceDelta": 0.00, "ingredientDelta": { "creamer": 1 } },
    { "id": "creamer2", "label": "+2 Creamer", "priceDelta": 0.00, "ingredientDelta": { "creamer": 2 } }
  ]
}
```

```json
// customers/{customerId}
{
  "name": "Ms. Alvarez",
  "role": "staff",         // or "student"
  "roomNumber": "204",
  "pin": "hashed-value",
  "tabBalance": 12.50,
  "stamps": 3,
  "stampsRequired": 5
}
```

```json
// memberships/{customerId}
{
  "planId": "dailyDrinkPass",
  "status": "active",
  "startDate": "2026-08-01",
  "renewsOn": "2026-09-01",
  "drinksUsedToday": 0,
  "lastUsedDate": "2026-08-27"
}
```

```json
// orders/{orderId}
{
  "customerId": "cust_204",
  "customerName": "Ms. Alvarez",
  "roomNumber": "204",
  "status": "preparing",   // received | preparing | ready | picked_up
  "createdAt": "2026-08-28T13:02:00Z",
  "items": [
    {
      "productId": "DRK01",
      "name": "Redcat House Iced Coffee",
      "customizationSummary": "Iced, 2 creamer, 1 sugar",
      "selectedOptionIds": ["creamer2", "sugar1"],
      "price": 3.50
    }
  ],
  "paymentMethod": "tab",   // tab | membership | cash_card | reward
  "total": 3.50
}
```

---

## 4. Customer Tabs & Start-of-Month Balance Loading

The existing "Room Wallet" is exactly this feature — a prepaid balance a customer draws down as they order.

- **Who holds a tab?** Currently the file is teacher/room-number based. Decide explicitly whether "customers" means staff only, or students too — this affects whether an account is tied to a room number or an individual person. (Flagged again in Section 15.)
- **How money gets loaded**: given that minors are running the register, the simplest and lowest-risk default is **staff-assisted manual loading** — a customer hands cash/check to a staff member, who logs the amount in the POS (mirrors the existing "Update Wallet Balance" console). This avoids the PCI compliance, transaction fees (~2.9% + $0.30), and adult-account-holder requirements that come with real online payment processors.
  - If self-serve online reload is wanted later, Stripe or Square are the standard options — just note it needs a responsible adult as the account holder and a linked business bank account.
- **Deducting on order**: use a Firestore **transaction** (read current balance, verify sufficient funds, write the new balance) rather than a plain read-then-write, so two near-simultaneous orders can't both succeed against a balance that only existed once.
- **Insufficient balance policy** (decide explicitly): recommend **blocking** the order with a friendly "add funds" prompt rather than allowing a negative balance — a small student-run business has no good way to chase down a negative balance later.
- **Monthly cadence**: a tab doesn't need special "monthly" logic — balance is just a running number staff top up whenever a customer hands them money. Consider an optional reminder ("your balance is low — top up for next month!") in the last week of each month.

---

## 5. Customer Rewards Program

The existing "Punch Stamps ⭐ X/5" concept is a good, easy-to-understand model — recommend keeping it as the default, but making it data-driven rather than hardcoded:

- Store `stampsRequired` in a config doc (not hardcoded in the UI) so staff can change the threshold without touching code.
- Track `stamps` earned and a running count of rewards redeemed per customer.
- When a customer reaches the threshold, show an "🎉 Free drink ready!" banner in both the POS and Customer app.
- Redeeming a reward decrements the stamp count by the threshold and logs a **$0.00 ledger entry** tagged `type: reward_redemption` — keep it in the ledger even though no money changes hands, so sales reporting still shows it happened.
- **Decision to confirm**: do membership-covered daily drinks (Section 6) also earn a stamp, or only separately-paid purchases? Recommend the latter, to avoid a membership drink both being "free" *and* earning progress toward another free drink.
- A points-based system (e.g., 1 point per $1 spent) is a viable alternative if you want rewards to scale with spend rather than purchase count — more flexible, but more to explain to a fast-moving customer. Start with the punch-card model; keep the schema loose enough (`stamps` as a number) that it could evolve into points later.

---

## 6. Optimizing for School-Staff Customers

Since the primary customer is a teacher ordering during a short window — passing period, prep period, lunch — often mid-task on a phone or classroom computer, the Customer App needs to be fast: ideally under 30 seconds from opening the app to placing the order.

- **Fast identification**: room number + a short PIN (or a saved badge/QR they scan), not email/password sign-up.
- **"Order my usual" button**: surface each customer's most-ordered item (or an explicitly saved favorite) pre-filled with their usual customizations, for true one-tap ordering.
- **Order-ahead / scheduled pickup**: let a customer pick a pickup or delivery time tied to the school's bell schedule (e.g., "ready by 2nd period passing time"), since many staff can't step away from a classroom on demand.
- **Pickup vs. delivery flag**: "I'll pick up" vs. "deliver to my room" — useful both for staff runners and for what the TV board displays (a runner needs to see the destination room).
- **Large tap targets, minimal typing** — same visual menu-grid style already used in the POS.
- **Ready notification**: a push or email alert when the order is ready, since staff generally won't be watching the TV board.

---

## 7. Inventory: Stock Levels & Low-Stock Alerts

- Inventory really lives at the **ingredient** level (coffee, milk, creamer, sugar, cups, lids), not just the finished-drink level — a product should be automatically marked "sold out" the moment *any one* of its required ingredients runs out, even if everything else is well-stocked.
- Each ingredient doc carries `qtyOnHand`, `lowStockThreshold`, and `reorderAmount` (see schema in Section 3).
- **Automatic availability**: before rendering the menu, check each product's recipe against current ingredient stock; if any required ingredient is below what one unit needs, mark that product unavailable automatically — rather than relying on a staff member to manually flip a switch (which is how the current file's `qty` field works today).
- **Low-stock alerting**: keep the existing red/green stock badges in the POS Stock Room tab, and add an automated daily digest — a scheduled Cloud Function that checks ingredient levels each morning and emails/texts the staff sponsor a "running low" list, since a badge only helps if someone happens to be looking at that tab.
- **Restock logging**: keep the quick "+5 / -5" adjustment buttons, and log *who* restocked, *when*, and *how much* was added — useful both operationally and for the student-run business's own recordkeeping/accounting class.

---

## 8. Ingredient-Level Depletion When Orders Are Placed

This is the mechanic that makes "using creamer depletes the creamer inventory" work.

1. Every product has a **recipe** — a list of ingredient IDs + base quantities (see Section 3's `products/DRK01` example).
2. Every customization/modifier a customer selects adjusts that consumption, via each modifier option's `ingredientDelta` (see Section 3's `modifierGroups/creamer` example) — e.g., choosing "+2 creamer" adds 2 units of the `creamer` ingredient on top of the recipe base.
3. At checkout, for each line item: flatten the base recipe + all selected modifiers into one combined ingredient-quantity list, then decrement each ingredient's `qtyOnHand` accordingly.
4. **This must happen inside a single Firestore transaction per order** — read current quantities for every ingredient the order needs, confirm enough stock exists for *all* of them, then write every decrement together. This closes a real race-condition risk in the current file's `bumpStock` function, which does a plain read-then-write with no transaction, meaning two near-simultaneous orders could both "succeed" against stock that only existed once.
5. If any ingredient would go negative, reject that line item at checkout with a clear "out of stock" message rather than letting inventory silently go negative.

---

## 9. Order Customization System

- Model customization as reusable **modifier groups** (Section 3 shows an example), each with:
  - A **selection type**: `single` (e.g. Ice Level: none / light / regular / extra — pick exactly one) or `multiple` (e.g. Creamer: 0–3 units).
  - A **min/max** number of selections.
  - Each **option** carrying both a `priceDelta` (usually $0 for most drink customizations) and an `ingredientDelta` (feeds directly into Section 8's depletion logic).
- Attach the relevant `modifierGroupIds` to each product — a bakery item, for instance, wouldn't offer "Ice Level."
- **Important**: both the POS App and the Customer App should read customization options from this same shared data, rather than each app hardcoding its own list — this guarantees staff and customers always see identical options and pricing.
- Store the chosen customization on the order line item both as machine-readable option IDs *and* a human-readable summary string (e.g. `"Iced, 2 creamer, 1 sugar"`) for quick display on the POS ticket, the ledger, and the TV board.

---

## 10. Monthly Membership Program

- Define plans in a `membershipPlans` collection, e.g.:
  ```json
  { "name": "Daily Drink Pass", "price": 20.00, "billingPeriod": "monthly",
    "dailyDrinkLimit": 1, "eligibleProductIds": ["DRK01","DRK02","DRK03","DRK04"] }
  ```
  (Restricting eligible products lets you decide, for example, that bakery items aren't included in the flat monthly fee.)
- Each subscribing customer gets a `memberships/{customerId}` record (Section 3 shows the shape), tracking `drinksUsedToday` and `lastUsedDate`.
- **Daily reset**: rather than running a scheduled job at midnight, simplest is to **compute "used today" on the fly** — when a customer orders, compare `lastUsedDate` to today's date; if it's a new day, treat `drinksUsedToday` as 0 before checking eligibility. This needs no extra scheduled infrastructure.
- **At checkout**: if the customer has an active membership covering that product and hasn't used today's allotment, that line item is priced at $0.00, tagged `paymentMethod: membership` in the ledger (so sales reporting still shows it happened), and ingredients are still deducted normally.
- A second drink the same day, or a product outside the plan, is charged normally against the tab/cash.
- **Renewal policy** (decide explicitly): recommend **manual staff renewal** at the start of each month rather than auto-charging the tab, with the app flagging "membership expires in X days" so staff can prompt the customer in person.
- Show membership status clearly in both apps — POS needs to know not to charge for a covered drink; the Customer App should show "1 of 1 drinks used today" so people aren't surprised.

---

## 11. Product & Ingredient Images

- **Products**: every menu item needs at least one photo (the existing `imgUrl` field pattern is fine to keep). Recommend switching from the current hotlinked Unsplash stock photos to **real photos of the actual drinks/food**, uploaded to Firebase Storage — customers should see what they're actually getting, and stock photos can visibly mismatch the real product.
- **Ingredients**: an optional but useful photo per ingredient serves two audiences — (1) new student staff learning what's what in the stock room, and (2) an "ingredients" view for customers checking for allergies or preferences.
- Practical handling:
  - Resize/compress images before upload (roughly 800px wide, JPEG/WebP) so the TV board and mobile Customer App stay fast on school wifi.
  - Always have a fallback/placeholder image so the UI never breaks for a product missing a photo.
  - Store an `altText` field alongside each `imgUrl` for screen-reader accessibility.

---

## 12. Roles, Accounts & Security

Three access tiers:

| Role | Can do |
|---|---|
| **Admin / sponsor teacher** | Manage products, ingredients, pricing, membership plans; view all financials |
| **Staff (student baristas)** | POS access — take orders, adjust stock, load customer tabs |
| **Customer** | Place orders; view only their own tab, rewards, membership, and order history |

- **Staff login**: a short PIN tied to a staff profile is a reasonable, fast option for students at a register.
- **Customer identification**: room number/name + PIN, matching the pattern already in the file — avoids full email/password friction for a quick, spur-of-moment order.
- **Firestore Security Rules are the piece currently missing** and are essential once real money and student data are involved — e.g., only authenticated staff should be able to adjust ingredient quantities or prices; a customer should be able to read only their own data and create orders, but never directly edit their own balance.
- Because some customers here are minors, collect only what's operationally necessary (name + room/grade is likely enough), and have school IT/administration sign off on the data collection and hosting choice before launch.

---

## 13. TV Display App

- **Read-only, no login, no interactive controls** — it simply listens to `orders` where `status` is `received`, `preparing`, or `ready`.
- Suggested layout: two or three columns by status ("In Progress" / "Ready for Pickup"), sorted oldest-first, showing customer name/room + the customization summary string from Section 9. **No pricing or payment info** should appear on a public screen.
- Orders should drop off the "Ready" column automatically after a set time (e.g. 10 minutes) or when staff mark them picked up, so the board doesn't fill up.
- Kiosk resilience: auto-reload the page every few hours, handle Firestore listener reconnects gracefully after a wifi drop, and show a small "last updated" timestamp so staff can spot if the board has frozen.

---

## 14. Recommended Tech Stack Summary

- **Frontend**: HTML/JS + Tailwind (consistent with the current file), deployed via Firebase Hosting as 3 apps/sites in one project.
- **Backend**: Firebase Firestore, restructured into the collections in Section 3, plus Firebase Storage for images, Firebase Auth (even a lightweight custom-PIN/custom-token approach) for the role-based security in Section 12, and Cloud Functions for the scheduled/atomic logic in Sections 7, 8, and 10.
- Keep building inside the existing `redcat-brew` Firebase project rather than starting over — the config, wallet, stamp, and product-image patterns already there are a solid foundation to extend.

---

## 15. Open Decisions to Confirm Before Building

Gathered together for quick reference — each is called out in context above:

1. Do "customers" mean staff/teachers only (room-based accounts), or do students also hold individual accounts?
2. Manual staff-assisted balance loading only, or also self-serve online payment (Stripe/Square)? Who would be the responsible adult account holder?
3. Insufficient-balance policy: block the order, or allow limited negative-balance credit?
4. Rewards: keep the punch-card model or move to points? Do membership-covered drinks count toward rewards progress?
5. Membership renewal: manual staff renewal each month, or auto-charge the tab?
6. Who is authorized as "admin" vs. "staff," and how are PINs issued/reset?
7. What data-retention and privacy expectations does the school have for storing minors' names, room numbers, and order history?
