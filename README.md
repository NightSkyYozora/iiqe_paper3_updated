# IIQE Paper 3 — 2024 Question Bank & Study Notes

A self-contained study pack for the **Insurance Intermediaries Qualifying Examination (IIQE) Paper III — Long Term Insurance**, Hong Kong. It pairs a single-file interactive question bank with a comprehensive, bookmarked PDF.

**Refresh reference year: 2024.** The subject content is the official **IIQE Paper III Study Notes, 2022 Edition**, which remains the current official text; the 2024 review updated examination-administration values (fees and handbooks) and ran a fresh editorial QA pass over the question banks. See [2024 refresh: what changed and what did not](#2024-refresh-what-changed-and-what-did-not).

---

## Deliverables

| File | What it is | Use |
|---|---|---|
| **[index.html](index.html)** | Single-file interactive question bank. No dependencies, no network calls, no account. | Upload this to GitHub Pages; open it locally by double-clicking. |
| **[IIQE_Paper3_QuestionBank.html](IIQE_Paper3_QuestionBank.html)** | Identical copy of `index.html` under a descriptive filename. | Local/offline copy or sharing as an attachment. |
| **[IIQE_Paper3_Study_Notes.pdf](IIQE_Paper3_Study_Notes.pdf)** | 2024 updated, comprehensive study notes: **126 pages** (cover + 125 numbered pages), A4, clickable contents, PDF bookmarks and glossary. | Read on a tablet/laptop or print. |
| [README.md](README.md) | This guide: hosting, features, provenance, verification and limits. | Start here. |

The earlier iteration files (`IIQE_Paper3_Swarm_Paper.html`, `IIQE_Paper3_Swarm_Study_Notes.pdf`, `IIQE_Paper3_Cram_Sheets.pdf`) and the working folders (`work/`, `build/`, `notes/`, `official-sources-source-pdfs/`) are left in place. **Nothing was deleted.** They are not part of the canonical 2024 deliverable; use `index.html` and `IIQE_Paper3_Study_Notes.pdf` above.

---

## What is inside the question bank

| Bank | Questions | What you get | Default? |
|---|---:|---|---|
| **Paper 3 Question Bank** (core) | **1,582** | Answer key + written explanation for every question; 2024 editorial QA applied. | **Yes** |
| **Long Term Mock v230** | **263** | Questions + printed answer key only. The source mock has no written rationales. | Optional |
| **Scanned English bank** | **1,476** | Supplementary OCR archive from a low-resolution scan. Answer key + explanation recovered; wording can contain OCR noise. | Optional (clearly labelled) |
| **All three banks** | **3,321** | Combined pool. | Optional |

The core bank matches the printed bank's chapter counts exactly: **183 · 363 · 368 · 331 · 337 = 1,582**.

### Practice
- One question at a time, with the five official chapter filters, focus filters (Everything · Not yet attempted · Answered incorrectly · Bookmarked · Answered correctly), free-text search, shuffle, **Go to** question, and keyboard shortcuts.
- Click an option (or press **A–D**) to answer and see the correct answer in green, your wrong choice in red, and the written explanation. **Reveal answer** (or **R**) shows the answer without counting it as an attempt. **Try again** clears that question's record.
- **Reading mode** shows every correct answer and explanation up front; it does not affect your stats.
- **Bookmark** a question with the star or **B**. Your place, filters and answers survive a refresh or closing the tab.
- Keys: **A–D** answer · **← / →** move · **R** reveal · **B** bookmark.

### Mock exam
- **Full mock:** 50 questions / 75 minutes — the real Paper III format. Also **Half mock** (25 / 38 min) and **Quick set** (10 / 15 min).
- Questions are drawn at random from the chosen source. You can sit a mock from the core bank, Mock v230, the scanned OCR bank, or all three.
- Countdown timer, question palette, previous/next, flags, changeable answers, and **no feedback until you submit**. Refreshing resumes the same paper.
- Auto-submits at zero. Scored against the official **70% pass mark** (35/50; 18/25; 7/10). No negative marking; unanswered questions count as incorrect.
- Results show the score ring, pass/fail verdict, correct/incorrect/unanswered/time, full answer review (wrong and skipped open first), and written explanations where the source has them.
- Mock history is saved and shown on both **Mock exam** and **Progress**.

### Mistake review
- Every wrong practice answer and every bookmark from the active bank is collected automatically.
- Wrong answers include your choice, the correct choice and the explanation; **Drill these misses** starts practice filtered to them. Answer a missed question correctly on retry and it leaves the missed list. Bookmarks stay until you unstar them.

### Progress
- Attempted, accuracy, correct/incorrect, bookmarks, official-weight chapter coverage, overall coverage ring and mock history.
- **Export backup** downloads a JSON file of practice answers, bookmarks, mock history and preferences. **Import backup** restores it (with confirmation). **Reset progress** clears browser-saved progress after an explicit confirmation.
- Banks are switchable in the top bar; **Progress**, **Mistake review** and the sidebar counts follow the active bank.

### Design and devices
- Dark desktop layout modelled on the supplied reference: deep-navy background, compact left rail, focused question card, teal/cyan accents and a moon toggle for light mode. Fully responsive down to 360 px with a slide-out navigation drawer.
- **No external requests**, CDN, fonts, analytics or trackers. Fonts are the system's Segoe UI stack; everything else is inline HTML/CSS/JS/SVG. All three banks and all logic are inside the one file.
- Accessible basics: semantic buttons, visible focus rings, `aria-pressed`/`aria-current`, status roles for feedback, keyboard operation, reduced-motion support and a print stylesheet.

---

## 2024 refresh: what changed and what did not

### What did **not** change — the subject text
- The **official IIQE Paper III Study Notes remain the 2022 Edition**, effective for examinations from **24 October 2022**. The matching 2022 syllabus, the five chapter weights (**10 / 20 / 24 / 24 / 22**), and the exam format (**50 MCQs, 75 minutes, 70% pass, four options, no negative marking**) are unchanged.
- The IA circular of **18 November 2024** published **2024 Editions only for Paper I (Principles and Practice of Insurance) and Paper V (Investment-linked Long Term Insurance)** to reflect the revised AML/CTF Guideline. It did **not** publish a 2024 Edition of Paper III, and no Paper III corrigendum applies.
- No Paper III technical value in the notes or question bank was changed merely to carry a “2024” label. Values in the core bank (e.g. VHIS deduction ceiling **HK$8,000** per insured person, QDAP/MPF TDVC **HK$60,000** each, QDAP tax deduction for a couple **HK$120,000**, HKMC Annuity Plan age **65+**, medical withdrawal cap **HK$300,000**) remain the examinable 2022-edition values.

### What the 2024 refresh updates — administration
- **Examination fees for Paper III, for examinations from 1 April 2024:** PPME **HK$195**, CSME **HK$265**, RIME **HK$850 per paper**. (The 2024 fee notice of 14 February 2024 set the PPME/CSME fees; the RIME fee is in the 2024 RIME handbook.)
- **PEAK handbooks effective 2 October 2024:** the PPME/CSME and RIME handbooks.
- **RIME** remains available for Papers I, II and III only, to non-licensees, with the conditions described in the notes.

### What the 2024 companion edition adds
- **PDF:** a “2024 update at a glance” note, a new **Question-bank alignment** table (weights vs the 1,582-bank counts), 2024 fee/handbook review, corrected edition references and rebuilt contents/bookmarks. No 2025/2026 fee or handbook claims remain in the notes.
- **Question bank:** a “2024 refresh” About panel in Progress; 2024-checked badges on repaired rows; and a source-verified editorial pass over the core bank.

### 2024 editorial QA on the question bank
- All **1,582 core questions are answerable**. The six core rows that were incomplete/ambiguous after initial OCR were reconstructed from the supplied PDF's page images. 2024 marks on rows mean “reviewed/repaired in this pass”, not that the underlying syllabus changed.
- Repair classes included: duplicate distractors (replaced with non-key distractors or the full printed set), garbled Roman-numeral combinations restored from source, stems merged with options or the next question, missing options/explanations, and keys reconciled where the printed key contradicted the printed explanation. Source page references are in the check notes under `work/` (`legacy_qa_report.md`, `lead_check/`, `qa_render/`).
- **Long Term Mock v230** and the **scanned English bank** are retained in full as supplementary banks. Mock v230 prints only an answer key. The scanned bank is an OCR archive from a low-resolution file; it is deliberately **not** the default and carries an on-screen OCR warning. Treat its wording as lower confidence.

> **Not official.** This is an unofficial study aid compiled from the three question-bank PDFs you supplied plus the official study notes. It is not an IA, VTC or PEAK publication. Question banks are practice material, not real examination papers. Verify anything that affects a booking or a real exam against PEAK's current handbook.

---

## Hosting on GitHub Pages

1. Create a repository, e.g. `iiqe-paper3`.
2. Upload **[index.html](index.html)** to the repository root. To make the “Study notes PDF” links work, also upload **[IIQE_Paper3_Study_Notes.pdf](IIQE_Paper3_Study_Notes.pdf)** to the same root (keep the exact filename).
3. In the repository: **Settings → Pages → Build and deployment → Deploy from a branch**; choose branch `main` and folder `/ (root)`; **Save**.
4. Wait for the Pages URL, e.g. `https://<your-username>.github.io/iiqe-paper3/`.

`index.html` is the only file the app needs to run. The other banks, styles, icons and scripts are embedded. You can also open `index.html` straight from disk — no server needed.

### How progress is saved
- Progress is stored in **this browser's `localStorage`** under the key **`iiqe.p3.2024.v1`**. It is not stored in the HTML file, not sent to a server, and not shared between users.
- On GitHub Pages, each visitor gets their own progress in their own browser, tied to that Pages origin. The same browser will see the same progress when returning to the same URL. Opening a local `file://` copy is a different origin and has separate progress.
- Clearing browser site data, using private/incognito windows or switching browser/profile/device will lose or separate progress. Use **Progress → Export backup**, then **Import backup** to move it.
- The app works fully offline; only the PDF link opens a local/relative file.

---

## How to use the pack

1. **Skim the chapter** in the PDF with the official weight in mind — Chapters 3 and 4 together are 48% of the paper.
2. **Drill that chapter** in the question bank: chapter filter → answer → read the why → keep misses in **Mistake review**.
3. When a chapter is consistently above the 70% line, sit a **Quick set** or **Full mock** (50/75). Review every wrong or flagged question.
4. In the final days, use the **Rapid Revision**, numbers table, distinction grids and glossary at the back of the PDF. Export a progress backup if you want a record.

The PDF's section numbers follow the official 2022 Edition, so any point can be checked against the official text. The full notes are reference material; the normative source remains the official IA/PEAK Study Notes.

---

## PDF details

- **126 pages** total: cover + 125 numbered pages of A4.
- **Typeface:** Segoe UI throughout (Segoe UI Semibold/Bold for headings, Segoe UI Black for chapter numerals), dark-blue on white — chosen for on-screen and print readability.
- **Navigation:** clickable contents page with accurate page numbers, nested PDF bookmarks (cover, contents, all five chapters and their sections, Rapid Revision, Glossary), running footers.
- **Contents:** About the exam (format, weighting, 2024 update, question-bank alignment), How to use, four-week study plan, exam-day strategy, all five chapters in official section order, chapter recaps, Rapid Revision (numbers, guideline matrix, distinctions, one-page chapter cram sheets, 24-hour checklist), and a 125+ term glossary.
- Rebuilt with the existing `build/assemble.py` pipeline (paged-media print via Edge). Page count/bookmark/TOC checks are in `work/notes_2024_work/`.

---

## Sources

### Files you supplied
- `Paper 3 Question bank.pdf` — 1,582-question core bank (unofficial, 2cexam; answer key + explanations).
- `Long+Term+Insurance+(Paper+3)+(Eng)+Mock+Questions_ver+230 (2).pdf` — 263-question mock bank (answer key only).
- `IIQE paper 3 english-30062022123740-0001.pdf` — scanned 1,476-question supplementary bank (OCR archive).
- `SN_P3_eng_2022.pdf` — official IIQE Paper 3 Study Notes, 2022 Edition (source text for the PDF notes).

### Official / 2024 verification
- [IA — Insurance Intermediaries Qualifying Examination](https://www.ia.org.hk/en/supervision/reg_ins_intermediaries/insurance_intermediaries_qualifying_examination.html)
- [IA circular, 18 November 2024 — Study Notes for IIQE](https://www.ia.org.hk/en/legislative_framework/circulars/reg_matters/files/Cir_dd_18112024_IIQE_StudyNotes.pdf)
- [Paper III syllabus 2022](https://www.ia.org.hk/en/supervision/reg_ins_intermediaries/files/LT_syl_eng_2022.pdf)
- [Paper III Study Notes 2022](https://www.peak.edu.hk/exam/doc/SN_P3_eng_2022.pdf)
- [PEAK PPME/CSME handbook 2024 (file dated Oct 2024)](https://www.peak.edu.hk/exam/en/doc/IIQE_handbook_English_202410.pdf)
- [PEAK RIME handbook 2024 (file dated Oct 2024)](https://www.peak.edu.hk/exam/en/doc/rime/IIQE_RIME_Handbook_English_202410.pdf)
- [PEAK FAQ — examinations held on or after 1 April 2024](https://www.peak.edu.hk/exam/en/doc/website_FAQ_IIQE_MPFE_en_202403.pdf)
- [PEAK fee adjustment notice, 14 February 2024](https://www.peak.edu.hk/exam/sc/2022-04-14-%E8%B0%83%E6%95%B4%E4%BF%9D%E9%99%A9%E4%B8%AD%E4%BB%8B%E4%BA%BA%E8%B5%84%E6%A0%BC%E8%80%83%E8%AF%95%E8%B4%B9%E7%94%A8-12042022)

Saved source copies gathered during research are in `work/sources_2024/` and `official-sources-source-pdfs/`. Some PEAK URLs (including files dated 202410) have since been refreshed by PEAK and may now return later revisions; the local copies include those newer revisions. The **2024** facts in this pack were confirmed from the 18 November 2024 IA circular, PEAK's 14 February 2024 fee notice, and the 2024-dated handbook/FAQ pages indexed at review time, not from the later revisions.

---

## Verification and known limits

- Browser QA scripts (`work/final_ui/test_ui.py`, `work/final_ui/test_edges.py`) exercise desktop, mobile, practice, feedback, reveal/retry, reading mode, search, chapter/focus filters, bank switching, bookmarks, review, timed mock start/answer/reload/resume/flag/submit/fail/auto-submit/result, history, export/reset/import, theme, and responsive breakpoints. The console log is in `work/final_ui/test_*.log`; screenshots are in `work/final_ui/shots/`.
- PDF QA checks page count, bookmarks, internal TOC page numbers, full-card presence, text extraction and missing markers; see `work/notes_2024_work/`.
- **OCR is inherently imperfect.** The core bank was editorially checked and 2024 repairs were verified against source page images; minor wording artefacts may remain. The scanned bank is supplementary and noisier. If a question looks wrong, trust the official Study Notes and the chapter explanation over the question wording.
- **No internet sync.** “Online progress” means browser-local progress on the GitHub Pages address. There is no login, server database or cross-device sync.
- **Source rights.** The official study notes are IA/PEAK copyright. The third-party question banks were supplied by you for this study pack. Confirm you have the right to publish them before making the repository public.

*Pack built in the session working directory `C:\Users\Admin\Documents\IIQE_PAPER3`. No source PDFs were modified and no files were deleted; earlier output files were left in place.*
