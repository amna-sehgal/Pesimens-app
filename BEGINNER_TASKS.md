# Beginner Tasks

This project welcomes beginner-friendly contributions focused on public-facing UI and documentation.

These tasks are intentionally scoped to help first-time contributors understand the repository structure, workflow, and coding style before moving on to larger issues.

---

# 🎨 UI and Landing Page

## 1. Improve Landing Page Responsiveness

**Difficulty:** Beginner
**Estimated Time:** 20–60 mins

### Suggested Files

* `frontend/src/pages/LandingPage.tsx`
* `frontend/src/components/`

### Goal

Improve spacing, layout balance, and responsiveness across mobile, tablet, and desktop breakpoints.

### Possible Improvements

* Reduce excessive spacing on smaller screens
* Improve button and text alignment
* Prevent horizontal overflow
* Improve responsive typography scaling

### Acceptance Criteria

* No horizontal scrolling on mobile devices
* Layout remains visually balanced between `320px` and `1440px`
* Existing functionality is preserved
* No console errors introduced

---

## 2. Add Small UI Polish Improvements

**Difficulty:** Beginner
**Estimated Time:** 15–45 mins

### Suggested Files

* `frontend/src/components/`
* `frontend/src/pages/`

### Goal

Improve visual consistency and accessibility across public-facing pages.

### Possible Improvements

* Improve spacing consistency
* Add hover/focus states to buttons
* Improve typography hierarchy
* Improve color contrast for readability
* Standardize section padding and margins

### Acceptance Criteria

* UI remains consistent with the existing design language
* Changes work across desktop and mobile
* Interactive elements remain keyboard accessible
* No broken layouts or overlapping elements

---

## 3. Create Reusable UI Components

**Difficulty:** Beginner–Intermediate
**Estimated Time:** 30–90 mins


### Suggested Files
- frontend/src/pages/LandingPage.tsx
- frontend/src/components/Navbar.tsx
- frontend/src/components/Footer.tsx

### Goal

Reduce repeated UI code by introducing reusable components.

### Example Components

* Buttons
* Section headers
* Cards
* Empty states
* Loading skeletons
* Badges or pills

### Acceptance Criteria

* Component is reusable and configurable through props
* Styling follows existing Tailwind CSS conventions
* No duplicated hardcoded UI blocks
* Component naming remains clear and consistent

---

# 📚 Documentation

## 4. Improve Contributor Documentation

**Difficulty:** Beginner
**Estimated Time:** 15–45 mins

### Suggested Files

* `README.md`
* `CONTRIBUTING.md`
* `docs/QUICK_START_GUIDE.md`

### Goal

Make onboarding easier for first-time contributors.

### Possible Improvements

* Clarify setup instructions
* Improve wording and formatting
* Add troubleshooting notes
* Improve command explanations
* Add missing headings or examples

### Acceptance Criteria

* Instructions are easy to follow
* Markdown formatting is clean and consistent
* Commands and links work correctly
* Documentation remains beginner-friendly

---

## 5. Add Architecture or Flow Diagrams

**Difficulty:** Beginner–Intermediate
**Estimated Time:** 30–60 mins

### Suggested Files

* `README.md`
* `docs/`

### Goal

Improve understanding of the public frontend architecture and project structure.

### Possible Improvements

* Add Mermaid diagrams
* Visualize frontend structure
* Add contribution workflow diagrams
* Document high-level component relationships

### Acceptance Criteria

* Diagrams render correctly on GitHub
* Information remains high-level
* No private infrastructure or secrets are exposed

---

# 🛠 Developer Experience

## 6. Improve Formatting and Repository Consistency

**Difficulty:** Beginner
**Estimated Time:** 15–30 mins

### Suggested Files

* Markdown documentation files
* Frontend formatting configuration files

### Goal

Improve readability and maintain consistency across the repository.

### Possible Improvements

* Standardize markdown formatting
* Improve code block consistency
* Fix spacing and heading inconsistencies
* Improve list formatting

### Acceptance Criteria

* Formatting changes remain focused and minimal
* No unrelated file modifications
* Existing documentation structure is preserved

---

# 🚀 How to Start

1. Pick a small task and open an issue describing your proposed change.
2. Wait for confirmation before starting work.
3. Create a branch from `dev`.
4. Keep PRs focused on one improvement area.
5. Submit screenshots for UI-related changes.

## Recommended Git Workflow

```bash
git checkout dev
git pull origin dev
git checkout -b feat/your-task-name
```

## Before Submitting a PR

```bash
cd frontend
npm install
npm run dev
```

Make sure:

* the app runs successfully
* no console errors are introduced
* screenshots are attached for UI changes
* your PR description clearly explains the improvement

