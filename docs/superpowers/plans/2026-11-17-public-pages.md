# Public Pages Implementation Plan

> **For agentic workers:** Execute inline using the executing-plans workflow. The user has approved implementation in the current workspace. Review the final diff before delivery.

**Goal:** Apply the approved public-page layout without floating job-search panels or large image-background headers.

**Architecture:** Share one namespaced Vue header between the three requested pages. Preserve existing API contracts and job-search behavior. Keep company directory layout and filtering inside its page component.

**Tech Stack:** Vue 3, vue-i18n, Axios, CSS, Vite; Chromium/Playwright for browser verification.

## 1. Baseline
- [x] Start the existing Vite dev command.
- [x] Create a temporary browser fixture harness and assert that the search has no sticky positioning or overlap and that requested headers are compact; confirm the old UI fails these checks.

## 2. Shared header
- [x] Create `src/components/shared/PublicPageHeader.vue`: eyebrow, title, description, optional image and metadata slot. Use namespaced styles and existing blue/orange colors.
- [x] Use `grid-template-columns: minmax(0, 1.15fr) minmax(0, 1fr)` on desktop and one column on mobile. Clamp long titles to two lines and descriptions to three. Images reserve their aspect ratio and fall back to text-only layout on error.
- [x] Integrate into `Blog.vue`, preserving `perPage = 8` and article loading/category/pagination behavior.
- [x] Integrate into `CategorieEvenementPublic.vue`, using the category image directly and removing only the obsolete background-image probe/style/watcher.

## 3. Company directory
- [x] Update `Entreprises.vue` to use the header and a separate search/filter band. Keep the existing public companies and referentials requests and search/sector matching.
- [x] Give company cards left-aligned identity, a logo fallback, sector, location, description, translated counts and the existing company-detail route.
- [x] Add event count labels in the French and English company locales.

## 4. Job search
- [x] Update only the search-band layout in `Annonces.vue`: static positioning, no negative margin, no shadow/card frame. Retain the native controls, mobile filter toggle, requests, reset, pagination and favorite controls.

## 5. Verification and delivery
- [x] Run the browser harness against actual Vue rendering with fixture API data. Verify filters, search, pagination, favorite interaction, both languages, header bounds and widths 320/390/768/1440 plus landscape.
- [x] Run `npm run build` and `git diff --check`; inspect screenshots and review the final diff.
- [x] Commit each changed file separately with conventional messages and no co-author. Verify a clean frontend working tree. Do not rebuild Graphify or push/deploy.

## Verification evidence

- Baseline browser assertion failed for the old sticky search, then passed after integration.
- Final Chromium fixture checks passed in French and English: headers, company search and sector filters, empty/reset state, broken-logo and header-image fallback, eight articles per page and category/page navigation, job filters and favorites by mouse/keyboard.
- Responsive checks passed at 1440, 768, 390 and 320 pixels, plus 844 × 390 landscape. No viewport overflow was observed in these cases.
- Production build passed: 894 modules; existing bundle-size advisory only.
- Independent read-only code review found no remaining important issue.
- Separate commits per file, without co-author; Graphify was not rebuilt.
