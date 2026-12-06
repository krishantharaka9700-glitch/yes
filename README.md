# Akuru (අකුරු)

**Akuru** is a self-contained, single-file bilingual web application (`akuru.html`) designed for Sinhala-speaking learners to master **1,000 English words**, **complete English grammar & sentence building**, **Sinhala Wijesekera typing across 50 progressive speed levels (1,000 Sinhala words) with live keyboard simulation**, and **interactive bilingual word games**.

---

## Key Modules

| Module | Coverage | Core Features |
| :--- | :--- | :--- |
| **English Vocabulary Hub** | 1,000 unique words across 20 categories (50 words each) | 3D flip flashcards, Sinhala meanings & phonetic guides, Web Speech API audio (`1.0x` and `0.7x`), paginated searchable dictionary, mastery tracker, and bilingual Quick Quiz (`EN → SI` / `SI → EN`) |
| **Grammar & Sentence Lab** | 12 Tenses, 8 Parts of Speech, Active/Passive Voice, Modals, Articles, Prepositions, Conditionals, WH-Questions, Direct/Indirect Speech | Interactive **SVO vs. Sinhala SOV Sentence Builder** with color-coded blocks and audio playback, plus a 12-sentence word-ordering practice exercise |
| **Sinhala Typing Studio** | 1,000 unique Sinhala words across 50 progressive levels (20 words/level) | Interactive **Wijesekera Sinhala Keyboard** (English key, Normal & Shift Sinhala characters, finger-zone color coding, hover key inspector), **Live Typing Simulation Mode** (Slow / Normal / Fast), speed progression from **12 WPM (Level 1)** to **65 WPM (Level 50)**, and a **Singlish-to-Sinhala Free Typing Pad** |
| **Word Game Arcade** | Powered by the 1,000-word bilingual bank | **Word Scramble** (keyboard & tile controls, audio clues, hints, lives, streaks) and **Speed Match** (6×2 matching board with `+5s` board-clear bonus), difficulty selector (`Easy 90s`, `Normal 60s`, `Hard 45s`), and Web Audio sound effects |

---

## How to Run

No installation, build step, or backend server is required:

1. Download or locate `akuru.html`.
2. Open `akuru.html` directly in any modern web browser (Chrome, Edge, Firefox, or Safari).
3. An internet connection is recommended on first load for Google Fonts (`Inter` and `Noto Sans Sinhala`) and CDN assets.

---

## Sinhala Typing Progression (Levels 1–50)

| Level Range | Tier | Target Speed (WPM) | Focus |
| :--- | :--- | :--- | :--- |
| **Levels 1–10** | ආරම්භක (Beginner) | 12 – 21 WPM | Home row & short everyday words |
| **Levels 11–20** | මධ්‍යම 1 (Intermediate I) | 22 – 32 WPM | Vowel signs & pillam combinations |
| **Levels 21–30** | මධ්‍යම 2 (Intermediate II) | 33 – 43 WPM | Shift-layer letters & multi-syllable words |
| **Levels 31–40** | උසස් (Advanced) | 44 – 54 WPM | Speed drills & compound words |
| **Levels 41–50** | ප්‍රවීණ (Master) | 55 – 65 WPM | High-speed complex Sinhala vocabulary |

### Using the Live Keyboard Simulation
1. Open the **සිංහල ටයිපින් (50)** tab and select any level (1–50).
2. Choose a simulation speed (`Slow`, `Normal`, or `Fast`) and click **Simulation බලන්න (Watch Simulation)**.
3. Watch the visual Wijesekera keyboard highlight each required key (and **SHIFT** when needed) while the live callout explains which Sinhala letter sits on each key.
4. Hover over or click any key on the on-screen keyboard to inspect both its **Normal** and **Shift** Sinhala characters plus recommended finger placement.

---

## Technical Stack & Persistence

- **Architecture**: Single self-contained HTML5 file (`akuru.html`) with inline CSS and vanilla JavaScript.
- **Libraries (via CDN)**:
  - Tailwind CSS `3.4.17`
  - Lucide Icons `0.460.0`
  - Canvas Confetti `1.9.3`
  - Google Fonts: `Inter` & `Noto Sans Sinhala`
- **Browser APIs**:
  - **Web Speech API** (`speechSynthesis`) for English word and sentence pronunciation.
  - **Web Audio API** for synthesized UI and game sound effects (with header mute toggle).
  - **`localStorage`** (key: `akuru_v2_state`) to save XP, mastered English words, best WPM per typing level, Word Game high score, and UI language preference (`සිං / EN`).

---

## Customization

- **Add or edit vocabulary**: Update `RAW_EN_WORDS` and `EN_CATEGORIES` inside the `<script>` block of `akuru.html`.
- **Adjust typing levels or WPM targets**: Modify `SI_TYPING_LEVELS` in `akuru.html`.
- **Reset saved progress**: Clear the `akuru_v2_state` entry from your browser's `localStorage`.
