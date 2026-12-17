# 04. UI and UX

**Why this matters:** people adopt systems that are clear and fast to use. A consistent look also makes training easier.

## Foundations

- MUST build every screen with Tailwind CSS and shadcn/ui components (`03-stack.md`). Add components with the shadcn CLI; do not hand-write equivalents.
- MUST use the shadcn/ui theme tokens (CSS variables such as `--primary`, `--background`) for colors. No hard-coded colors in components.
- MUST support light and dark mode (`next-themes`), defaulting to the user's system setting.
- MUST be responsive: usable from 360 px (phone) to large monitors.
- SHOULD set the brand by changing the theme tokens and the logo only.

## Layout patterns

| Pattern | Use | Components |
|---|---|---|
| App shell | Every logged-in page: collapsible sidebar, top bar with search and user menu | `Sidebar`, `DropdownMenu`, `Avatar` |
| List page | Browsing records | Data table with search, filters, sort, pagination, bulk actions |
| Detail page | One record with tabs (overview, activity, files) | `Tabs`, `Card`, `Badge` |
| Form | Create and edit | `Form` (react-hook-form + Zod), in a page or `Sheet`/`Dialog` for short forms |
| Dashboard | Managers' numbers | `Card` with KPIs, charts |
| Board | Records with stages (pipelines) | Kanban columns with drag and drop, if the brief has stages |

## Every screen MUST handle

- **Loading**: skeletons, not blank pages.
- **Empty**: a short message and the main action ("No contacts yet. Add contact").
- **Error**: a plain message and a way to retry; details go to Sentry, not to the user.
- **Success**: a toast (`Sonner`) after saving or deleting.
- **Confirmation**: an `AlertDialog` before destructive actions.

## Usability

- MUST keep the main task of each page reachable in one click.
- MUST show only actions the user's role allows (`06`); the server still enforces it.
- MUST paginate lists on the server; never load unbounded data.
- SHOULD keep filters and pagination in the URL so links can be shared.
- SHOULD use plain business words from the brief, not technical words.
- Dates, numbers and currency MUST use the user's locale (`Intl` APIs).

## Accessibility (WCAG 2.2 AA)

- MUST be fully usable with the keyboard, with visible focus.
- MUST label every input and icon-only button.
- MUST keep text contrast at 4.5:1 or more.
- MUST NOT rely on color alone to show status.

## Languages

- If the brief lists more than one language, MUST use `next-intl` with all text in message files from the start. Otherwise keep text in one place per feature so it can be translated later.

## Done when

- [ ] All screens use shadcn/ui components and theme tokens.
- [ ] Loading, empty, error and success states exist on every page.
- [ ] Pages work at 360 px width and in dark mode.
- [ ] Keyboard-only navigation works on the main flows.
