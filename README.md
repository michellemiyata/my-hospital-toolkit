# My Hospital Toolkit — Physical A5 Booklet & Digital Companion

**Making Hospital Information Easier to Understand** — A unified UX/UI and service design prototype combining an **8-page printable A5 patient information booklet** with an optional **QR-linked accessible digital web application**.

## Included Formats in This Repository

1. **Interactive Web Prototype & Booklet Flipbook (`index.html`)**
   - **Interactive 8-Page A5 Booklet Preview**: Flip through facing pages on desktop or single pages on mobile.
   - **Print & A4 Imposition View**: Supports both double-sided A4 saddle-stitch imposition (`[8|1]`, `[2|7]`, `[6|3]`, `[4|5]`) for folding and stapling, and sequential A5 pages (`1–8`).
   - **Communication-First Digital Toolkit**: Non-linear, five-category accessibility toolkit prioritizing **Help Me Communicate** (*"Show staff what you need."* — Talk Cards, Show to Staff, Read Aloud), alongside independent **Directions**, **Visit Guide**, **Checklist**, **Accessibility Support** (**Larger Text**, **Dark Mode**, **High Contrast**), and a local global search bar.
   - **Configurable QR Code**: Dynamically generates a real scannable ISO QR code on Page 1 (Front Cover) and Page 8 (Back Cover) when a deployed URL is entered.

2. **Print-Ready PDFs**
   - `My-Hospital-Toolkit-A5-Booklet.pdf` — All 8 sequential A5 pages ($148 \times 210\text{ mm}$).
   - `My-Hospital-Toolkit-A4-Imposed-Print.pdf` — 4 A4 landscape faces imposed for double-sided printing, folding in half, and stapling along the spine.

## Research Traceability (V1 Usability Testing → V2 Design Iteration, Participants P1–P5)

### Final V2 Design Refinements (Requires Further Usability Validation)

- **Consistent Cross-Interface Labels:** Standardized terminology across the homepage, bottom navigation, search results, sections, and physical booklet: **Help Me Communicate** / **Talk to Staff**, **Directions**, **Visit Guide**, **Checklist**, and **Accessibility Support**.
- **Simplified Communication Card & Talk Cards Heading:** Shortened the primary card subtitle to *"Show staff what you need."* and changed the Talk Cards heading to sentence case (**Talk Cards** + *"Tap a card to show staff what you need."*).
- **Reduced Repetitive Navigation & Scroll Clearance:** Removed redundant header and inline shortcuts while keeping immediate communication access in the fixed bottom bar, and increased bottom padding (`pb-28`) so the fixed navigation never obstructs content while scrolling.
- **Validation status:** Documented as final V2 design refinements requiring further usability testing.

### Additional V2 Accessibility & Clarity Refinements (Requires V2 Usability Testing)

- **Navigation Separation & Clarity:** Separated **Talk to Staff** (default primary view) and **Directions** into independent bottom navigation buttons alongside **Checklist** and **Accessibility**; renamed **Visit Steps** to **Visit Guide** and **Jump to Where to Go** to **Find Hospital Directions**.
- **Plain-Language Controls & Filters:** Replaced abbreviations with full plain-language labels (**Larger Text**, **Dark Mode**, **High Contrast**, **Support Services**).
- **Respectful, Complete Talk Card Labels:** Updated Talk Cards to **Call my support person**, **Please use simple words**, **I need a quiet break**, and **What happens next?**, matching complete spoken and displayed messages across both the digital toolkit and physical A5 booklet.
- **Patient-Only Navigation:** Moved research findings and developer/print controls out of the patient-facing top navigation bar and separated research documentation below the patient footer links.
- **Validation status:** Documented as additional V2 design refinements requiring validation during V2 usability testing.

### Research-Based Design Rationale — Communication-First & Non-Linear Navigation

- **Finding:** Restrictive sequential navigation and insufficient prioritization of communication support.
- **Participant feedback:** Users should be able to access relevant support without following mandatory steps. The toolkit should focus more strongly on communication support for people with disabilities.
- **V1 design:** Sequential hospital journey with numbered steps and a wayfinding-focused structure.
- **V2 design response:** Non-linear, communication-first navigation with immediate access to Talk Cards and accessibility support.
- **Expected benefit:** Greater user independence, reduced cognitive load, and more flexible access to communication support.
- **Validation status:** Requires V2 usability testing.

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
