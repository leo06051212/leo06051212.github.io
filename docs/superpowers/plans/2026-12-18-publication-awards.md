# Publication Awards Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Publish the verified MCSoC recognition and support future publication awards.

**Architecture:** Use HugoBlox awards metadata in Pages CMS. Read the same list in the CV generator; link the original publication and English news.

**Tech Stack:** Hugo 0.161.1, Pages CMS, Python, ReportLab, GitHub Pages.

**Spec:** `docs/superpowers/specs/2026-12-18-publication-awards-design.md`

## Global Constraints

English. No changes to the 2025 title, author list, DOI or BibTeX. Use 2026 as award year. Publish only a screenshot of the certificate.

## Review Focus

- Papers without awards retain their layout.
- Multiple awards appear separately in the CV.
- Award text cannot become PDF markup.
- The certificate excludes neighbouring documents.
- Video, award links and badge remain usable on narrow screens.

### Task 1: Connect the CMS, publication and CV

**Files:** `.pages.yml`, `scripts/cv_data.py`, `scripts/cv_pdf.py`, `tests/test_cv_pdf.py`, `tests/test_site_contract.py`.

**Interfaces:** Optional `awards` list with name, issuer, date (year string), url and note. Export plain CV labels in `CvPublication.awards: tuple[str, ...]`.

- [ ] Test missing CMS support and the PDF fixture: `self.assertEqual(text.count("Demo & Design (2026)"), 1)`, plus a second name-only award and no note. Run `python -m unittest tests.test_cv_pdf tests.test_site_contract` and expect red.
- [ ] Add fields, read award labels and render them escaped in the same publication entry. Run the same tests, expect green; commit the feature.

### Task 2: Publish the award story and verify presentation

**Files:** `content/publications/2025-12-15-a-review-of-fpga-driven-llm-acceleration/index.md`, `content/blog/2026-12-16-mcsoc-video-award.md`, `static/uploads/blog/mcsoc-2026-certificate.png`, `assets/css/custom.css`, `tests/test_generated_site.py`.

**Interfaces:** The theme uses Task 1's list for badges; add a video link and featured flag. Use the award date for the blog.

- [ ] Check the rendered citation and detail HTML for `self.assertIn("MCSoC Best Viewed Video Award", page.text)` and the video URL. Verify missing on baseline.
- [ ] Capture certificate only, check visually, add English story, presentation and award. Keep the badge on its own line and check mobile wrapping.
- [ ] Rebuild CV and site, run `python -m unittest discover -s tests` and `python scripts/check_built_site.py public --base-path / --content content` for green results. Inspect PDF and screenshot. Commit.

## Release

Review the diff, push only to production master and confirm live HTML, certificate and CV.
