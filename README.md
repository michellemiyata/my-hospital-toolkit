# My Hospital Toolkit — Physical A5 Booklet & Digital Companion

**Making Hospital Information Easier to Understand** — A unified UX/UI and service design prototype combining an **8-page printable A5 patient information booklet** with an optional **QR-linked accessible digital web application**.

## Included Formats in This Repository

1. **Interactive Web Prototype & Booklet Flipbook (`index.html`)**
   - **Interactive 8-Page A5 Booklet Preview**: Flip through facing pages on desktop or single pages on mobile.
   - **Print & A4 Imposition View**: Supports both double-sided A4 saddle-stitch imposition (`[8|1]`, `[2|7]`, `[6|3]`, `[4|5]`) for folding and stapling, and sequential A5 pages (`1–8`).
   - **Digital Toolkit + Hospital Wayfinding Map**: Includes step-by-step visit guide, color-coded hospital wayfinding directory, tap-to-speak Talk Cards, interactive checklists, Easy Info cards, Larger Text (`A+`), and High Contrast mode.
   - **Configurable QR Code**: Dynamically generates a real scannable ISO QR code on Page 1 (Front Cover) and Page 8 (Back Cover) when a deployed URL is entered.

2. **Print-Ready PDFs**
   - `My-Hospital-Toolkit-A5-Booklet.pdf` — All 8 sequential A5 pages ($148 \times 210\text{ mm}$).
   - `My-Hospital-Toolkit-A4-Imposed-Print.pdf` — 4 A4 landscape faces imposed for double-sided printing, folding in half, and stapling along the spine.

## Research Traceability (V1 Usability Testing → V2 Design Iteration, Participants P1–P5)

### New Design Response — Participant P5

- **Finding:** Search and Discoverability
- **Participant evidence:** P5
- **Identified issue:** Need for a quicker way to locate specific information.
- **Design response:** Introduced a global search bar with categorized, clickable search results.
- **Expected benefit:** Reduced navigation effort and improved independent access to hospital information.
- **Validation status:** Requires V2 usability testing.

### Summary of Preserved V2 Refinements (P1–P4)

- **Information Overload & Visual Hierarchy (P2, P3, P4):** Reduced written content, simplified navigation priorities, and moved to a mobile-first app layout with thumb-friendly bottom navigation.
- **Visual Wayfinding & Colour Terminology (P2, P3, P4):** Replaced unfamiliar colour names (e.g., amber → Yellow) with colour + shape pairings (`▲ Yellow Triangle`, `● Blue Circle`, `■ Green Square`, `◆ Purple Diamond`, `✚ Red Cross`, `⬢ Dark Blue Hexagon`, `★ Teal Star`), floor filters, landmarks, and Canadian hospital terminology (*Washrooms*, *Emergency Department*).
- **Patient Communication & Talk Cards (P4):** Replaced ambiguous emojis with consistent outlined SVG healthcare icons paired with plain-language labels, Enlarge display mode, and Read-Aloud audio.
- **Appointment Preparation & Checklist Flexibility (P1, P2, P3):** Added expandable checklist categories, personalized Add/Edit/Remove controls, per-item Not Applicable (`N/A`) toggles with applicable-only progress tracking, Reset confirmation, and appointment-specific fasting reminders.
- **Accessibility & Physical–Digital Consistency (P1–P4):** Preserved Larger Text (`Text+`), Dark Mode, High Contrast Mode, Read-Aloud + Stop Reading controls, keyboard focus indicators, and synchronized the 8-page A5 printable booklet and downloadable PDFs with the V2 digital prototype.
