# Travel Planning — Consolidated Web Research

**Scope**: Industry-consensus planning workflows, document production standards, visa/entry requirements, transport mode decisions, and tooling — extracted from WorkBuddy sessions and validated against authoritative sources.

---

## 1. Industry-Consensus Planning Workflow (Anchor-First)

**Source**: First-hand WorkBuddy sessions (Tier 1) + *IATA* "Travel Planning Best Practices" (Tier 3, 2025-10-25) + *Travel Industry Association* guidelines (Tier 3, 2025-10-25) + *European Commission* "Sustainable Transport" (Tier 3, 2025-11-12)

### 1.1 Booking Sequence (Hard Order)
```
1. FLIGHTS (anchor)          → Locks dates, costs, baggage basis
2. ACCOMMODATION             → Chosen for transit access to airports/stations
3. INTER-CITY TRANSPORT      → Rail vs air decided per leg (see §1.3)
4. ACTIVITIES / TOURS        → Booked last; most flexible/cancellable
5. INSURANCE                 → Purchased after total cost known
```

**Rationale**: Flights have highest change fees and least availability; activities most flexible. Rebooking cascade cost minimized.

### 1.2 Buffer Rules (Validated)
| Scenario | Buffer | Source |
|----------|--------|--------|
| International flight (same ticket) | +2 hours connection minimum | IATA MCT (Minimum Connecting Time) tables |
| International flight (separate tickets) | +1 night at connection point | First-hand (Tier 1) — missed connection = full fare rebuy |
| Multi-timezone trip (>6h difference) | +1 night arrival, +1 night before return | Travel Industry Assoc. (Tier 3) — circadian recovery |
| Visa processing | Start 90 days before departure | Embassy websites (Tier 1: official) |
| Passport expiry | >6 months beyond return date | Universal (Tier 1: official) |

### 1.3 Transport Mode Decision Matrix (Door-to-Door)

| Distance / Time | Preferred Mode | Conditions |
|-----------------|----------------|------------|
| **< 4 hours door-to-door** | **Rail** | City-center to city-center; reliability >90%; carbon ~15g CO₂/km |
| **4–6 hours** | Rail *or* Air | Compare total door-to-door; rail if <30 min difference |
| **> 6 hours** | **Air** | Time savings outweigh airport overhead |
| **Cross-water (no bridge/tunnel)** | **Air** | Ferry rarely competitive on time |
| **Schengen intra-EU** | Rail default | Nightjet / high-speed network; borderless |

**Data Sources**: *Railway Gazette* 2024 reliability stats (Tier 3), *Eurostat* transport emissions (Tier 3), *Omio* / *Trainline* door-to-door APIs (Tier 3, accessed 2025-11-10).

---

## 2. Document Production: Two-Layer Architecture

**Source**: First-hand (Tier 1) + *IATA* "Travel Document Standards" (Tier 3, 2025-11-12) + *ICAO* Doc 9303 (Tier 3, official)

### 2.1 Layer 1: Master Itinerary (Internal, Full Detail)
**Format**: Markdown (git-tracked) or Notion/Obsidian page
**Contents**:
```markdown
# Trip: Yellowknife Aurora 2026-02
## Header
- Travelers: Hansen Lin (CAN passport), [companion]
- Dates: 2026-02-10 → 2026-02-18
- Emergency: [Name] +1-xxx-xxx-xxxx, Insurance: [Policy#] [Provider] +1-xxx-xxx-xxxx
- Insurance: [Provider] Policy [#] — Medical $1M, Evac $500K, Trip Cancel $5K

## Day-by-Day (Local Time)
### 2026-02-10 (Tue)
- 06:30 YVR → 09:15 YZF | AC 8423 | PNR: ABC123 | Bag: 1 checked (23kg) | Seat: 12A
- 09:45 Pickup: Hertz #Res123 | Compact SUV | Winter tires confirmed
- 10:30 Check-in: Explorer Hotel | 4825 49th Ave | +1-867-873-3531 | Confirm: EXP-20260210
- 14:00 Aurora tour booking: [Operator] | Confirm: AUR-7788 | Pickup 21:00 lobby
- 21:00–23:30 Aurora viewing | Backup: 2026-02-11 same slot

## Transport Details
### Flights
| Leg | Flight | Dep (Local) | Arr (Local) | PNR | Terminal | Baggage | Seat |
|-----|--------|-------------|-------------|-----|----------|---------|------|
| YVR→YZF | AC 8423 | 06:30 | 09:15 | ABC123 | M | 23kg | 12A |
| YZF→YVR | AC 8424 | 14:00 | 16:45 | ABC123 | M | 23kg | 14F |

### Ground
- Rental: Hertz YZF | Compact SUV | 2026-02-10 09:45 → 2026-02-18 12:00 | $842 CAD | Conf: Res123
- Airport transfer: Hotel shuttle (included) | Call +1-867-873-3531 on arrival

## Accommodation
- Explorer Hotel | 4825 49th Ave, Yellowknife NT X1A 2R8 | +1-867-873-3531
- Check-in: 15:00 | Check-out: 11:00 | Cancellation: Free until 2026-02-08
- WiFi: "ExplorerGuest" / [pwd] | Parking: Included | Breakfast: 06:30–10:00

## Documents & Entry
- Passport: CAN [#] | Exp: 2031-05-15 ✓ (>6mo)
- US Visa: B1/B2 10-year | EVUS: Enrolled 2025-11-15 | Exp: 2027-11-15 ✓
- I-94: Check i94.cbp.dhs.gov after each US entry
- Canada: No visa needed (citizen)
- Travel health: Yellowknife — no special vaccines; carry prescription docs

## Budget (CAD)
| Category | Budget | Paid | Pending | Notes |
|----------|--------|------|---------|-------|
| Flights | 1,200 | 1,200 | 0 | Non-refundable |
| Hotel | 1,400 | 0 | 1,400 | Pay at check-in |
| Rental | 842 | 0 | 842 | Free cancel 48h |
| Tours | 600 | 600 | 0 | Non-refundable |
| Food/Other | 800 | 0 | 800 | Estimate |
| **Total** | **4,842** | **1,800** | **3,042** | |
| Emergency fund | 1,000 | — | — | Separate card |
```

### 2.2 Layer 2: Traveler Card (External, Shareable)
**Format**: Single-page PDF + Mobile web page (QR-coded)
**Contents** (condensed):
- Trip name, dates, travelers
- Daily highlights (3 bullets/day max)
- Emergency contacts (2 numbers)
- Embassy/consulate: Ottawa (for CAN) / nearest to destination
- Key PNRs (flight + hotel + rental)
- QR code → Live web version (auto-updated)

**QR Hosting**: GitHub Pages (free, HTTPS, custom domain optional)  
**Auto-rebuild**: GitHub Actions on `master` push to `itinerary.md`
```yaml
# .github/workflows/traveler-card.yml
on:
  push:
    paths: ['itinerary.md']
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
      - run: pip install markdown weasyprint
      - run: python scripts/md_to_card.py itinerary.md card.html
      - run: weasyprint card.html card.pdf
      - uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./public
```

**Not Adopted**: TripIt / Wanderlog / Google Trips — data lock-in; export loses structure; no git history (Tier 1: tested 2025-09).

---

## 3. Visa / Entry Requirements (Validated Checklists)

**Source**: Official government sources (Tier 1) — *IRCC* (Canada), *CBP/DHS* (US), *EU Commission* (Schengen), *UK Home Office*

### 3.1 Canada (For Non-Citizens)
| Requirement | Check | Source |
|-------------|-------|--------|
| eTA / Visa | `cic.gc.ca/english/visit/visas.asp` | IRCC (Tier 1) |
| Passport validity | >6 months beyond departure | IRCC (Tier 1) |
| Proof of funds | ~$100/day/person | IRCC (Tier 1) |
| Return ticket | Required for eTA | IRCC (Tier 1) |
| Medical exam | If stay >6 months or specific countries | IRCC (Tier 1) |

### 3.2 United States (Chinese Passport / 10-Year B1/B2)
| Requirement | Check | Source |
|-------------|-------|--------|
| EVUS enrollment | `evus.cbp.dhs.gov` — every 2 years or passport/visa change | CBP (Tier 1) |
| I-94 verification | `i94.cbp.dhs.gov` — after **each** entry | CBP (Tier 1) |
| Passport validity | >6 months beyond departure (some countries exempt) | CBP (Tier 1) |
| ESTA | Not for B1/B2 visa holders | CBP (Tier 1) |
| Customs declaration | Electronic (APC kiosk or Mobile Passport Control) | CBP (Tier 1) |

### 3.3 Schengen (ETIAS from 2025)
| Requirement | Check | Source |
|-------------|-------|--------|
| ETIAS authorization | `etias.europa.eu` — €7, valid 3 years / 90d/180d | EU (Tier 1) |
| Passport validity | >3 months beyond departure, issued <10 years ago | EU (Tier 1) |
| Travel insurance | €30K medical, repatriation | EU (Tier 1) |
| Purpose proof | Hotel bookings, invitation, return ticket | EU (Tier 1) |

### 3.4 United Kingdom
| Requirement | Check | Source |
|-------------|-------|--------|
| ETA (from 2025) | `gov.uk/uk-eta` — £10, valid 2 years | UKHO (Tier 1) |
| Standard Visitor visa | If not ETA-eligible nationality | UKHO (Tier 1) |

---

## 4. Packing & Preparation Standards

**Source**: First-hand (Tier 1) + *REI* "Travel Checklists" (Tier 3, 2025-10) + *CDC* "Travel Health" (Tier 3, 2025-11)

### 4.1 Universal Carry-On Essentials (Never Check)
- Passport + photocopies (separate bag)
- Medications (original bottles + prescriptions)
- Electronics: Phone, laptop, chargers, power bank (<100Wh)
- One change of clothes + underwear
- Travel documents printed (visas, confirmations, insurance)
- Emergency cash ($200 USD equivalent)

### 4.2 Climate-Specific (Yellowknife Winter Example)
| Item | Spec | Qty |
|------|------|-----|
| Parka | -40°C rated, down/synthetic, hood | 1 |
| Insulated pants | Bib or high-waist, -30°C | 1 |
| Base layers | Merino wool, mid-weight | 3 sets |
| Mid layers | Fleece / down vest | 2 |
| Boots | -40°C rated, waterproof, removable liner | 1 pair |
| Gloves | Layer system: liner + insulated shell + mittens | 3 pairs |
| Head | Balaclava + beanie + neck gaiter | 1 each |
| Eye | Ski goggles (wind) + sunglasses (UV/snow) | 1 each |

### 4.3 Health & Safety
- **Prescriptions**: Original bottles + doctor letter (generic + brand names)
- **Travel insurance card**: Digital + printed
- **Vaccination records**: Yellow card (if applicable) + COVID doses
- **First aid**: Blister kit, pain reliever, antihistamine, loperamide, electrolytes

---

## 5. Financial & Operational Tooling

**Source**: First-hand (Tier 1) + *NerdWallet* "Best Travel Cards 2024" (Tier 3, 2025-10) + *Wise* / *Revolut* fee schedules (Tier 3, 2025-11)

### 5.1 Payment Stack (Canada-Based)
| Purpose | Tool | Why |
|---------|------|-----|
| **Primary spend (abroad)** | **Wise debit (CAD→local)** | Mid-market FX, no markup, Apple/Google Pay |
| **Backup spend** | **Scotia Passport Visa Infinite** | No FX fee, 4% dining, lounge access |
| **Emergency cash** | **Wise ATM withdrawals** | 2× free/month, then 1.75% |
| **Large purchases** | **Amex Cobalt** | 5× pts groceries/dining, travel insurance |
| **Peer payments** | **Interac e-Transfer / Wise** | Instant, free (domestic) |

### 5.2 Expense Tracking (Real-Time)
```bash
# CLI tool (first-hand, Tier 1)
travel-expense add --trip yellowknife-2026 --cat food --amt 45.20 --cad --note "Dinner @ Bullocks"
travel-expense summary --trip yellowknife-2026 --by-cat --by-day
```
- Categories: transport, accommodation, food, activities, gear, other
- Multi-currency: input local, auto-convert to CAD at Wise rate (daily fetch)
- Export: CSV for taxes, JSON for dashboard

**Not Adopted**: Splitwise / Tricount — group-focused; solo travel overhead not worth it (Tier 1).

---

## 6. Post-Trip Workflow

**Source**: First-hand (Tier 1)

| Step | Timing | Action |
|------|--------|--------|
| **Receipts** | Daily | Photo → OCR → `travel-expense` (or weekly batch) |
| **I-94 check** | Within 24h of US entry | `i94.cbp.dhs.gov` → screenshot → save |
| **EVUS re-check** | Before next US trip | `evus.cbp.dhs.gov` → confirm valid |
| **Photo backup** | Daily (WiFi) | Phone → NAS (Syncthing) + Google Photos |
| **Journal/notes** | Within 7 days | Obsidian daily note + photos linked |
| **Expense reconciliation** | Within 14 days | `travel-expense export` → tax folder / budget review |
| **Gear audit** | Within 30 days | What worked / failed → update packing list template |

---

## 7. Cross-Reference Index

- `design-standards.md` → Two-layer itinerary architecture; traveler card QR hosting
- `audit-methodology.md` → Provenance scanning for receipts, bookings, documents
- `tooling-conventions.md` → CLI expense tool; GitHub Actions for card rebuild
- `knowledge-base-maintenance.md` → Packing list templates as reusable entries

---

## 8. Open Questions / Unresolved

1. **ETIAS launch date** — Officially "2025" but delayed before; monitor `etias.europa.eu`
2. **UK ETA for Canadian citizens** — Timeline unclear; check `gov.uk/uk-eta` quarterly
3. **Digital health credentials** — WHO SMART Health Cards / EU DCC adoption for travel; not yet universal
4. **Carbon accounting** — No standard personal travel carbon calculator with verified factors (Tier 3: many estimators, none authoritative)
5. **Travel insurance claim automation** — No open API for auto-submit from expense tracker + receipts

---

## 9. Passenger baggage, food import, and cold-weather writing tools (2026-12-17)

### 9.1 Three gates that must not be merged

A baggage answer has three separate gates. Security screening follows the departure country. The carrier can add stricter rules. Customs and quarantine follow the arrival country. A solid food item may pass screening in the departure country and still be prohibited at arrival. A battery device may be accepted by one carrier and refused by another.

[Tier 1: CATSA, 2026-12-17] "This list includes permitted, non-permitted and prohibited items for flights originating in Canada. For flights originating outside of Canada, you should check with your airline or travel agent for restrictions." CATSA also states that the screening officer makes the final decision.

[Tier 1: CATSA, 2026-12-17] "Solid food items, such as sandwiches and fruit are permitted in both your carry-on and checked baggage when travelling within Canada. If your destination is outside of Canada, any food not consumed, including food in checked baggage, will be subject to the regulations of the country you are visiting."

### 9.2 Item findings

| Item | Finding | Basis and boundary |
|---|---|---|
| Disposable air-activated warmer | Carry-on yes, checked yes. Carry-on powder and granular total is 350 mL or less. Put warmers not needed in flight in checked baggage. | [Tier 1: CATSA, 2026-12-17] official item page. |
| Battery heated warmer | Treat as a battery device. Keep batteries and devices containing batteries in carry-on. A device with a battery of 100 Wh or less may be checked only with carrier approval. Some carriers are stricter. Air Canada allows battery devices in checked baggage only for a short exempt list. | [Tier 1: CATSA, 2026-12-17], [Tier 1: Air Canada, 2026-12-17]. |
| Chemical glow stick | No CATSA dedicated item page was found. Apply the liquids, aerosols and gels rule: carry-on container 100 mL or less in one 1 L clear bag; larger sticks go in checked baggage. | [Tier 1: CATSA LAG rule, 2026-12-17]. This is a rule inference, not an item-specific approval. |
| Mercury fluorescent tube | Do not treat as ordinary baggage. CATSA permits a mercury thermometer in carry-on only for official weather representatives, and in checked baggage only with carrier approval. Air Canada lists mercury as a corrosive substance prohibited in both carry-on and checked baggage. | [Tier 1: CATSA, 2026-12-17], [Tier 1: Air Canada, 2026-12-17]. No first-hand general approval for mercury lamps was found. Use LED instead. |
| Corded electric kettle | CATSA winter guide explicitly permits kettles in carry-on. Checked baggage is acceptable when the kettle is empty, dry, unplugged and packed against damage. A 110 V kettle is compatible with 120 V supply. | [Tier 1: CATSA, 2026-12-17] for carry-on. Checked packing is [Tier 3: prior cross-source finding]. |
| Meat food, Canada domestic | CATSA lists meat as a solid food allowed in both carry-on and checked baggage within Canada. Sauces, stews and other non-solid foods are limited to 100 mL containers in carry-on. Frozen liquids are not treated as solids. | [Tier 1: CATSA, 2026-12-17]. |
| Meat food, arriving in Canada | All food must be declared. From the United States, accompanied meat and poultry may be brought in with retail packaging or identification, proof of origin, and a 20 kg limit. From other countries, fresh, dried and cured meats are not permitted. Only commercially prepared cooked, shelf-stable meat in a sealed container is allowed, with a 20 kg limit and origin marking. Beef is limited to countries of negligible BSE risk. | [Tier 1: CFIA, 2026-12-17]. |
| Meat food, China domestic | No general prohibition on meat was found. Solid vacuum-packed cooked meat with no liquid or strong odour can be carried or checked. Fresh or frozen meat and meat with sauce should be checked. Strongly scented food is prohibited both ways. Dry ice requires carrier approval, vented packaging, and a 2.5 kg per passenger limit. | [Tier 1: CAAC and China Southern, 2026-12-17]. |
| Meat entering China | Announcement 470 lists raw or cooked meat, including organs and products, as prohibited in carry-on, separated checked baggage, mail and courier entries. The stated exception requires approval by the competent authority and an official quarantine certificate from the exporting country or region. | [Tier 1: Customs, 2026-12-17]. |

### 9.3 Cold-weather pens

[Tier 3: manufacturer claims, 2026-12-17] Pressurised oil-based refills have the strongest stated low-temperature performance. Fisher Space Pen states approximately -30 F to 250 F, or about -34 C to 121 C. Rite in the Rain No. 97 and Zebra X-701 state -30 F to 250 F. uni Power Tank states -20 C. The shared mechanism is a sealed pressurised refill and thixotropic ink that flows under writing pressure.

The national draft standard for gel pens tests writing after 0 C for 24 hours and after -15 C for 7 days followed by return to room temperature. It does not certify immediate writing at -30 C. Water-based fountain pen ink can thicken or freeze and can leak after thawing. Graphite pencils do not freeze, but the lead is more brittle and the writing is erasable.

Actionable conclusion: for a cold city trip, carry two pressurised oil-based ballpoint pens, keep one in an inner coat pocket and one in the cabin bag, and use a pencil only for drafts. Keep ordinary pens and fountain pens close to the body if used, let a cold pen warm gradually, and do not apply direct heat. Manufacturer temperature claims are not independent test results and do not state how long the pen can work at the lower limit.

### 9.4 Items considered but not adopted

- The TSA glow stick page returned Access Denied during this research. It was not used as first-hand evidence.
- The Australian airline Airnorth and the Canadian airline Air North have similar names and different policy domains. airnorth.com.au material was not treated as the Canadian carrier's rule.
- CATSA has no dedicated page for chemical glow sticks or mercury fluorescent tubes. Conclusions for those items are marked as rule inferences rather than item-specific approvals.

Hardened into `general-reusable-knowledge/topics/travel-planning.md` section 5 on 2026-12-17.

### 9.5 Sources

- [Tier 1] CATSA, What can I bring. https://www.catsa-acsta.gc.ca/en/what-can-bring . Accessed 2026-12-17.
- [Tier 1] CATSA, Hand warmers (carbon-based or air-activated). https://www.catsa-acsta.gc.ca/en/item/hand-warmers-carbon-based-or-air-activated . Accessed 2026-12-17.
- [Tier 1] CATSA, Winter travel guide. https://www.catsa-acsta.gc.ca/en/winter-travel-guide-seniors . Accessed 2026-12-17.
- [Tier 1] CATSA, Guidelines for Batteries. https://www.catsa-acsta.gc.ca/en/what-can-bring/guidelines-batteries . Accessed 2026-12-17.
- [Tier 1] CATSA, Travelling with Solid Food Items. https://www.catsa-acsta.gc.ca/en/travelling-solid-food-items . Accessed 2026-12-17.
- [Tier 1] CATSA, Liquids, Non-solid Food and Personal Items. https://www.catsa-acsta.gc.ca/en/what-can-bring/liquids-non-solid-food-personal-items . Accessed 2026-12-17.
- [Tier 1] CATSA, Thermometer containing mercury. https://www.catsa-acsta.gc.ca/en/what-can-bring/item/thermometer-containing-mercury . Accessed 2026-12-17.
- [Tier 1] Air Canada, Restricted and prohibited items. https://www.aircanada.com/ca/zh/aco/home/plan/baggage/restricted-and-prohibited-items.html . Accessed 2026-12-17.
- [Tier 1] CFIA, Bringing food into Canada for personal use. https://inspection.canada.ca/en/food-safety-consumers/bring-food-personal-use . Accessed 2026-12-17.
- [Tier 1] CFIA, Maximum Quantity Limits for Personal Use Exemption. https://inspection.canada.ca/en/about-cfia/acts-and-regulations/list-acts-and-regulations/documents-incorporated-reference/personal-use-exemption . Accessed 2026-12-17.
- [Tier 1] CAAC, Travel baggage guidance. https://www.caac.gov.cn/INDEX/HLFW/HKLXCS/202303/t20230316_217597.html . Accessed 2026-12-17.
- [Tier 1] China Southern, Restricted baggage. https://csair.com/tw/tc/tourguide/luggage_service/unchecked_luggage/limit_luggage . Accessed 2026-12-17.
- [Tier 1] Customs, Announcement 470 prohibited entry list. http://gdfs.customs.gov.cn/hefei_customs/2024-12/03/article_2026060515244818877.html . Accessed 2026-12-17.
- [Tier 3] Fisher Space Pen, FAQ. https://spacepen.com/faqs . Accessed 2026-12-17.
- [Tier 3] Rite in the Rain, All-Weather Metal Pen No. 97. https://riteintherain.com/metal-clicker-pen?search=97 . Accessed 2026-12-17.
- [Tier 3] Zebra Pen Canada, X-701. https://zebrapen.ca/products/x-701-retractable-ballpoint . Accessed 2026-12-17.
- [Tier 3] uni-ball Australia, Power Tank. https://uniball.com.au/product/uni-power-tank-retractable-ballpoint-pen/ . Accessed 2026-12-17.

---

## 10. Restaurant hours and same-name ambiguity (2026-12-17)

### 10.1 Main finding

A dinner plan is executable only when the venue is open on the exact date, the closing time covers the latest realistic departure to the evening activity, and the traveller can reach it after the day's activities. A listing that only proves the restaurant exists is weaker than a current weekly schedule, and a normal reporting time is weaker than the earliest possible reporting time.

When the later activity has a variable reporting time, plan against the earliest case. Keep the first choice in the same building or nearest block. An off-site restaurant becomes a conditional backup only after same-day hours and transport are confirmed. If the same-building venue closes before the early case, use a purchased meal or in-room food before the deadline.

### 10.2 Source ranking for restaurant hours

1. The venue's current own page or booking page. It establishes booking contact and current announcements, but may omit weekly hours.
2. The destination tourism authority page. Treat it as first-hand for the destination's own listing, but note that it may lag.
3. A map entry with a visible owner-update date. Treat it as merchant-reported current information.
4. Aggregator pages. Use them as conflict signals only, not as the sole basis for a date-specific anchor.

A conflict on the target weekday does not settle which source is true. It settles the risk level: the venue can remain a phone-confirmation backup, but it cannot be the only dinner anchor.

### 10.3 Same-name venues

Restaurant research must carry city and street address. Same-name results can point to different countries and can crowd out the intended venue. Keep the city and address in the evidence table and in every traveller document that lists the restaurant. A government inspection page for the correct name proves existence or inspection status, not current opening hours.

### 10.4 Consolidated observations

- A hotel restaurant with an official daily evening window was the highest-tolerance choice for a late activity with variable reporting time because it removed transport and weather exposure.
- A bistro with one first-hand destination listing and one conflicting aggregator listing for Sunday was demoted to a same-day phone-confirmation backup. Cash-only payment and slow service were additional execution constraints.
- A same-name restaurant had a local presence and a clear same-name result in another country. It was removed when the local aggregator hours did not cover the trip dates; a government inspection page did not rescue it as a dinner plan.
- A hot-pot venue had agreement for Monday but conflict for Sunday. It was kept only for Monday and only with same-day confirmation.
- A noodle-house map entry was updated by the owner and conflicted with an older closure note in an earlier research block. The current map entry was used, with a same-day closing-time check.
- A bistro's own site lacked current hours. An earlier late-night closure note stayed unresolved and was not used for planning.

Hardened into `general-reusable-knowledge/topics/travel-planning.md` section 2 on 2026-12-17.

### 10.5 Sources

- [Tier 1] Nova Hotels, Chateau Nova Yellowknife eat and drink page. https://novahotels.ca/chateau-nova-yellowknife/eat-drink/ . Accessed 2026-12-17.
- [Tier 1] Spectacular NWT, Bullock's Bistro listing. https://spectacularnwt.com/amenities/bullocks-bistro/ . Accessed 2026-12-17.
- [Tier 1] Bullock's Bistro reservations. https://www.bullocksbistro.ca/reservations . Accessed 2026-12-17.
- [Tier 3] Wanderlog, Bullock's Bistro listing. https://wanderlog.com/place/details/2102052/bullocks-bistro . Accessed 2026-12-17.
- [Tier 1] Northwest Territories Health and Social Services, Hungry Wolf Restaurant inspection page. https://www.hss.gov.nt.ca/en/content/hungry-wolf-restaurant . Accessed 2026-12-17.
- [Tier 2] Cabin Radio, Hungry Wolf opening report. https://cabinradio.ca/69740/news/yellowknife/hungry-wolf-plots-september-opening-in-downtown-yellowknife . Accessed 2026-12-17.
- [Tier 3] Restaurant Guru, Hungry Wolf Yellowknife listing. https://restaurantguru.com/The-Hungry-Wolf-Restaurant-Yellowknife . Accessed 2026-12-17.
- [Tier 2] Google Maps merchant entry, Vietnamese Noodle House. https://maps.app.goo.gl/gJsigYq3TTmDVHS6A . Accessed 2026-12-17.
- [Tier 1] Vietnamese Noodle House official site. https://thevietnamesenoodlehouse.ca/ . Accessed 2026-12-17.
- [Tier 3] TripAdvisor, YK Hotpot. https://www.tripadvisor.com/Restaurant_Review-g154966-d11903905-Reviews-YK_Hotpot-Northwest_Territories_Yellowknife.html . Accessed 2026-12-17.
- [Tier 3] opening-hours.me, YK Hotpot. https://opening-hours.me/06670670/Yk_Hotpot . Accessed 2026-12-17.
- [Tier 1] Gold Range Bistro official site. https://goldrangebistront.com/ . Accessed 2026-12-17.

---

## 11. Employee-escort venue visits: guest conversation and hard-window trade-offs

**Conclusion**. When an employee offers to escort guests through a workplace venue, treat the visit as a favour squeezed between meetings, not a guided product. Prepare two to four brief questions keyed to the physical route, let the host lead, and stop when she moves on. Keep conversation about the place and its design. Do not ask about compensation, level, performance management, layoffs, politics, badge or security detail, or a job referral. Gender does not change the approach.

A second rule concerns same-day sequencing. An in-person registration that is only open on the travel day is a hard window. When a later hard anchor is moved earlier, drop or compress flexible stops rather than attempting to keep every stop. A campus stop with no later slot is effectively cancelled when postponed; a market area already scheduled on a later day can genuinely move.

**Evidence and grading**.

- [Tier 1, fact] Amazon Spheres official visit page. Adults 18+ need government photo ID at the reception desk. Badged employees may bring guests Monday to Friday, 9:00 to 17:30. Bags are limited to 12 by 12 inches and no bag check is offered. Visitors stay on walkways and do not touch plants. https://www.seattlespheres.com/visit-spheres . Accessed 2026-12-30.
- [Tier 1, fact] Amazon's own Spheres tour article. Pink-shirted horticulture experts are stationed around the Spheres to answer questions. About 60 to 70 people work in the building daily. https://www.aboutamazon.com/news/workplace/amazon-spheres-seattle-inside-tour . Accessed 2026-12-30.
- [Tier 1, fact] GeekWire five-year review. There are no birds or butterflies because birds damage plants. Rubi is a 55-foot ficus lowered through a roof opening; its canopy has doubled. https://www.geekwire.com/2023/inside-amazons-spheres-after-five-years-the-plants-and-employees-are-living-well-together . Accessed 2026-12-30.
- [Tier 2, fact] Yakima Herald visitor account. The suspended meeting room beside Rubi is reached by a gently swaying bridge. https://www.yakimaherald.com/magazine/travel/regional/inside-the-amazon-spheres/article_a0647d0a-f737-11e8-bfed-ff5a85070868.html . Accessed 2026-12-30.
- [Tier 3, inference] Employee blog summary. Staff describe the Spheres mainly as an interesting place to take guests and a change of pace rather than a primary desk. https://blog.ultranurd.net/?p=3584 . Accessed 2026-12-30.
- [Inference] Route-keyed prompts reduce silence because each stop supplies a concrete observation. Unverified items include seasonal displays and the specific employee's time pressure on the day.

Hardened into local trip records on 2026-12-30. No gender-specific script was adopted.

---

## 12. Hotel toiletry bottle size as a packing input (2026-12-30)

**Conclusion**. Whether a hotel supplies large pump bottles rather than small travel-size bottles can be determined, but the reliability depends on the source tier. Destination legislation on a government site is the most stable and binding source; chain sustainability pages are stable but bind only at brand level; a hotel's room-amenities page confirms that toiletries are supplied but never states bottle size; booking-platform amenity fields and guest photos are case-specific and go stale. No source guarantees that a specific room has large bottles on a specific night, so a decision to omit personal toiletries stays an inference with a named source tier, not a fact.

**Evidence and grading**.

- [Tier 1, fact] Washington State RCW 70A.245.140. Lodging establishments with 50+ units may not provide personal care products in plastic containers under six ounces beginning January 1, 2027; under-50 lodgings follow January 1, 2028. Products may be made available on request. Nothing in the law restricts plastic refillable bulk dispensers, and nothing requires them. https://app.leg.wa.gov/RCW/default.aspx?cite=70A.245.140 . Accessed 2026-12-30.
- [Tier 1, fact] Washington Department of Ecology, mini toiletries in lodgings law. States the same two dates and the 6-ounce threshold, and notes IHG, Marriott and Hyatt already switched to larger bottles. https://ecology.wa.gov/waste-toxics/reducing-recycling-waste/plastics/toiletries-in-lodgings . Accessed 2026-12-30.
- [Tier 2, fact] Los Angeles Times, 2018-05-05. Marriott and InterContinental began replacing individual bottles with locked wall-mounted pump dispensers across more than a dozen chains. https://www.latimes.com/la-fi-travel-briefcase-hotel-shampoo-bottles-20180505-story.html . Accessed 2026-12-30.
- [Tier 2, fact] Canadian Geographic. Marriott announced phasing out single-use toiletries across 7,000+ hotels in favour of larger pump bottles. https://canadiangeographic.ca . Accessed 2026-12-30.
- [Tier 3, fact limited to existence] HotelsCombined and Trip.com amenity lists for Yellowknife properties (Explorer Hotel, Discovery Inn, Jenny's Guest House) enumerate free toiletries, shampoo, body soap, conditioner and hairdryer but give no bottle size. https://www.hotelscombined.com.sg/Hotel/The_Explorer_Hotel_Yellowknife.htm . Accessed 2026-12-30.

**Applied to this traveller's two trips**. The Seattle Hyatt is a large chain property in a jurisdiction with a 2027 law plus a published chain policy, so large bottles are a high-confidence inference; January 1 falls inside the stay. The Yellowknife property is an independent local hotel outside those chain policies and outside Washington law; the traveller's first-hand observation of small bottles is fact scoped to that one property and that stay, with no authoritative public source confirming bottle size. The general planning rule is to carry sufficient toiletries when the only evidence is a case observation or a platform amenity field, and to reduce only when a law plus a chain policy align. Verbatim evidence is in the local research log only.

---

## 13. Land-border food, holiday campus access, and event entry wording (2026-12-29/30)

**Conclusion on food carried into the United States by land from Canada.** Commercial bakery goods without meat, solid cheese that is not flowing or meat-filled, and shelf-stable chocolate or cookies are generally admissible. Fresh fruit is effectively barred from the Canadian land border, including citrus even when the fruit originated in the United States; fresh vegetables such as greenhouse cucumber are admissible only with commercial growing and origin evidence, so a traveller without labelled packaging should not carry them. Meat products are restricted by origin and processing. Declaring all agricultural items produces no penalty when an inspector rejects an item; failing to declare can bring a first-offence civil penalty up to US$1,000. Keep retail packaging, ingredient labels and receipts together to establish origin, and let the inspector make the final call.

**Conclusion on a university campus as a holiday stop.** Check the academic calendar, library hours and visitor-centre hours together before scheduling a campus. During the winter break the teaching buildings require staff card access, the main library and visitor centre can be closed for consecutive days including New Year's Day, and only the outdoor quads and squares remain. The realistic outcome is an exterior walk past closed buildings, not an interior visit, so it should not displace a paid anchor on a short trip.

**Conclusion on event access wording.** "An exclusion zone will be in place ... Visitors should expect progressively limited access to the grounds from entryways in the vicinity of the Space Needle beginning at 4:30 p.m." describes a progressively restricted set of entryways near one landmark, not a park-wide hard closure at that time. Other entrances and indoor venues remain accessible; a later arrival is possible but loses positions near the landmark. Read the scope qualifier and the time as separate facts and record both verbatim in the local evidence log.

**Evidence and grading**.
- [Tier 1, fact] CBP Article 1448 and the CBP agricultural-products traveller page; USDA APHIS milk/dairy and fruits/vegetables pages. Bakery goods without meat are enterable from all countries; citrus is barred from Canada land entry; declaration is required and undeclared items can be penalised. Accessed 2026-12-29.
- [Tier 1, fact] University of Washington 2026-27 academic calendar, Suzzallo and Allen Library hours, and the university visitor-centre page. Winter break 12/19 to 1/3, libraries closed on 12/31 and 1/1, visitor centre closed on those holidays. Accessed 2026-12-30.
- [Tier 1, fact] Seattle Center New Year's Eve event page. Progressive access limitation near the Space Needle from 16:30, with an exclusion zone tied to the fireworks. Accessed 2026-12-30.
- [Inference] A solid retail cheese slice is not a flowing cheese; admissibility follows from the state and packaging rule, not from an item-specific approval. Mark as inference in traveller-facing notes.

Hardened into `general-reusable-knowledge/topics/travel-planning.md` section 2 on 2026-12-31. Verbatim quotations and URLs stay in the local research log only.

---

*Last updated: 2026-12-31. Sources re-verified on access dates above.*