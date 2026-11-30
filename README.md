# Kitchen to Degree: Food Business Launchpad

An interactive, offline-ready single-page learning application designed for adult learners with **ADD** and **dyslexia** who are preparing to study a **business degree** and launch a **UK street food stall or small restaurant**.

Built as a self-contained HTML/CSS/JavaScript application (`kitchen-to-degree-launchpad.html`) with zero external dependencies, it runs directly in any modern web browser from a local PC or GitHub Pages—no server, installation, or internet connection required.

---

## Neurodivergent & Accessibility Features

Every screen includes a sticky top control bar and card-level tools tailored to reduce visual stress, decision fatigue, and reading overwhelm:

- **Visual Stress Paper Tints:** Instant switching between **Warm Cream**, **Soft Sage**, **Soft Blush**, and **Low-Glare Dark** themes, saved automatically in browser `localStorage`.
- **Dyslexia-Friendly Typography & Layout:** Clean sans-serif typography (`Verdana`), generous default sizing (`18px`), left-aligned short text chunks (`max-width: 78ch`), bolded key concepts, plus one-click **Wide Text** (expanded letter, word, and line spacing) and **A+ Font** (`21px`) toggles.
- **Built-In Read-Aloud (`Web Speech API`):** Every lesson, simulator, and quiz card includes a **Listen to Card** button (`en-GB` voice), **Stop** button, and playback speed selector (`0.85x`, `1.0x`, `1.15x`) that strips UI controls before reading clean card text aloud.
- **ADD Focus Mode:** Dims and subtly blurs the sidebar roadmap so only the active learning card stands out until hovered.
- **10-Minute Sprint Timer:** Gentle countdown timer (`10:00`) with **Start / Pause** and **Breather** reset controls to encourage short, low-pressure study sessions.
- **Confidence Engine (`localStorage`):** Tracks module completion from `0%` to `100%` and unlocks 4 progress badges (**Menu Math**, **Cash Captain**, **UK & Jargon**, and **Launch Ready**).

---

## Course Structure (Learn → Play → Check)

Each of the 5 modules follows a consistent three-card rhythm—**Learn** (bite-sized chunks), **Play** (hands-on simulator or mini-game), and **Confidence Check** (instant-feedback scenario question):

1. **Module 1: Menu Math & Profit**
   - **Concepts:** Cost of Goods Sold (COGS, 25%–32% food cost target), Gross Profit (GP), Break-Even Point, and the 3.5x–4x menu pricing rule.
   - **Interactive Lab:** *Street Food Profit & Break-Even Simulator* with live sliders for selling price, ingredient/packaging cost, daily pitch/fixed costs, and portions sold, plus a real-time stacked cost-to-profit breakdown bar.
2. **Module 2: Cash Flow vs. Profit**
   - **Concepts:** Why profitable kitchens still run out of cash due to payment timing gaps (e.g., 30-day catering invoices vs. upfront stock bills) and why a rainy-weekend cash buffer matters.
   - **Interactive Lab:** *4-Week Street Food Bank Balance Challenge* starting with £1,200 across four real-world trading scenarios (bulk packaging discounts, rainy market days, corporate lunch deposits, and urgent fridge repairs).
3. **Module 3: Degree Jargon & UK Food Setup**
   - **Concepts:** Translates university business terms (*Gross Margin*, *Working Capital*, *Fixed Overheads*, *Value Proposition*, *Sole Trader*, *PPDS Allergen Rule*) into plain kitchen English, alongside UK compliance essentials: free local council registration at least **28 days before trading**, **Natasha's Law** (14 major allergens & PPDS labelling), Level 2 Food Hygiene, and the FSA *Safer Food, Better Business* (SFBB) diary.
   - **Interactive Lab:** Clickable term flip-cards and a *Click-to-Match Jargon Buster* mini-game.
4. **Module 4: £100 Launch Marketing**
   - **Concepts:** The 3-second stall rule, sensory smell/sample hooks, and low-cost loyalty stamp cards.
   - **Interactive Lab:** *£100 Launch Promo Scenario Builder* across three street-food concepts (Loaded Bao Buns, Wood-Fired Halloumi & Lamb Flatbreads, Artisan Double Smash Burgers) with budget guardrails and estimated portion lift.
5. **Module 5: Business Degree & Launch Blueprint**
   - **Concepts:** A *Neurodivergent 3-Step Method for Business Degree Case Studies* (read the final question first & highlight only the core problem and numbers, apply the "Kitchen Lens", and structure answers with **PEEL** paragraphs).
   - **Interactive Lab:** Live-updating *1-Page Food Business Concept Card* builder, **Course Completion Certificate**, `.txt` download export, and print-friendly layout (`@media print`).

---

## Repository Contents

```text
kitchen_to_degree/
├── kitchen-to-degree-launchpad.html   # Complete self-contained interactive learning app
└── README.md                          # Project overview, accessibility features, and usage guide
```

---

## Quick Start

### Run Locally on Any PC or Mac
1. Clone or download this repository:
   ```bash
   git clone https://github.com/<your-username>/kitchen_to_degree.git
   ```
2. Open `kitchen-to-degree-launchpad.html` in any modern web browser (**Google Chrome**, **Microsoft Edge**, **Firefox**, or **Safari**).
   - *Tip:* Microsoft Edge and Google Chrome provide the best built-in `en-GB` voices for the **Listen to Card** feature.
3. Progress, theme preferences, and concept card entries save automatically to the browser on that computer.

### Host Free via GitHub Pages
1. Push `kitchen-to-degree-launchpad.html` (optionally renamed or copied as `index.html`) and `README.md` to your `kitchen_to_degree` repository.
2. Go to **Settings → Pages**, select your main branch, and save to access the course from any tablet, laptop, or desktop.

---

## Tech Stack

- **HTML5 & CSS3:** Semantic landmarks, ARIA labels, CSS custom properties for instant theme switching, responsive CSS Grid/Flexbox layout, and `@media print` stylesheets.
- **Vanilla JavaScript (ES6+):** Real-time financial and marketing calculators, stateful scenario engine, `window.speechSynthesis` text-to-speech reader, countdown sprint timer, `Blob` `.txt` file export, and `localStorage` persistence.
