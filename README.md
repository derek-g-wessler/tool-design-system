# Tool Design System

One stylesheet, `tools.css`, that makes every internal tool look like Junction: teal primary buttons, Roboto, grey page with white cards, a blue focus ring, and a dark mode that follows the computer's setting.

Open `demo.html` in a browser to see every component in light and dark (use the Auto / Light / Dark tabs at the top).

| File | What it is |
| --- | --- |
| `tools.css` | The stylesheet: tokens, then components. Everything is prefixed `jt-` so it can't clash with a tool's own CSS. |
| `demo.html` | Every component, with working examples to copy. |
| `README.md` | This guide. |

**Hosted copy (once the GitHub Pages repo is set up):**
`https://derek-g-wessler.github.io/tool-design-system/tools.css`

---

## Quick start

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>My tool</title>
  <link rel="stylesheet" href="https://derek-g-wessler.github.io/tool-design-system/tools.css">
</head>
<body class="jt">
  <main class="jt-page">
    <header class="jt-header">
      <div class="jt-header__text">
        <p class="jt-header__eyebrow">Converters</p>
        <h1 class="jt-header__title">Word → Learnosity JSON</h1>
        <p class="jt-header__subtitle">Paste Word content and get question JSON.</p>
      </div>
      <div class="jt-header__actions">
        <button class="jt-btn">Clear</button>
        <button class="jt-btn jt-btn--primary">Convert</button>
      </div>
    </header>

    <div class="jt-card">…</div>
  </main>
</body>
</html>
```

`class="jt"` on `<body>` turns on the base page styles (font, page color, headings, links, code). Leave it off if you're adding components to a page that already has its own base styles.

---

## How each kind of tool gets the CSS

| Kind of tool | How | Why |
| --- | --- | --- |
| **Web tools with a URL** (hosted pages, the My Tools page) | `<link rel="stylesheet" href="…/tools.css">` | One copy; a fix reaches every tool. My Tools links the local file: `../GitHub/tool-design-system/tools.css`. |
| **Single-file local HTML tools** (converters, Lingro importer, in `~/Documents/My Tools/Pages/`) | Paste the whole of `tools.css` into a `<style>` block in the file's `<head>`. | They must work offline and be emailed as one file. The Roboto `@import` just falls back to the system font offline. |
| **claude.ai artifacts** | Paste `tools.css` into a `<style>` block. | Artifacts can't load outside stylesheets reliably. |
| **Flask apps** (Autojunction control panel) | Copy `tools.css` to `static/tools.css` and link `{{ url_for('static', filename='tools.css') }}`. | Works on a partner's EC2/Docker box with no internet assumptions. |
| **Node apps** (Activity Studio) | Copy into the app's public/static folder, or link the hosted URL. | Same as Flask. |

**Pasted copies don't update themselves.** The version is on line 2 of `tools.css` (`v1.6`). When the file changes, re-paste it into tools you still use. Keep your tool's own CSS in a *separate* `<style>` block after it, so re-pasting is a clean swap.

---

## Tokens

Use the variables, never hex values, so dark mode works automatically.

| Group | Variables |
| --- | --- |
| Page and surfaces | `--jt-bg`, `--jt-surface`, `--jt-surface-sunken`, `--jt-surface-muted` |
| Text | `--jt-text`, `--jt-text-2` (labels), `--jt-text-muted`, `--jt-text-disabled` |
| Lines | `--jt-border`, `--jt-border-strong`, `--jt-stripe` (Admin table head and even rows) |
| Brand | `--jt-accent` (primary fill), `--jt-on-accent`, `--jt-accent-text` (teal text), `--jt-accent-soft`, `--jt-teal`, `--jt-magenta` |
| Side rail | `--jt-rail-bg`, `--jt-rail-text`, `--jt-rail-text-strong`, `--jt-rail-line`, `--jt-rail-raised`, `--jt-rail-hover`, `--jt-rail-active`, `--jt-rail-active-line`, `--jt-rail-search` |
| Links and focus | `--jt-link`, `--jt-focus` (always blue, never teal) |
| Status | `--jt-{info,success,warning,danger}-{bg,fg,line}`, `--jt-danger` |
| Type | `--jt-font`, `--jt-font-mono`, `--jt-text-xs` … `--jt-text-3xl` (11, 13, 14, 16, 18, 24, 32px); `--jt-text-page` (20px, Admin page title); `--jt-icon-md` (20px) and `--jt-icon-lg` (24px) for icon glyphs |
| Space | `--jt-space-100` (4px) … `--jt-space-1600` (64px), Junction's names |
| Radius | `--jt-radius-sm` 4px (inputs), `-md` 8px (buttons), `-lg` 12px (cards), `-full` |

**Theme:** follows the OS. Force one with `<html data-theme="light">` or `data-theme="dark"`.

**Where the values come from:** Junction's design system (the "Junction" design system artifact and `_design-tokens.scss` in the Junction frontend). Junction has no dark theme, so the dark colors are derived here.

---

## Components

| Component | Classes | Notes |
| --- | --- | --- |
| Page | `.jt-page` (`--narrow`, `--wide`) | Centred column with padding. |
| Page header | `.jt-header`, `__text`, `__eyebrow`, `__title`, `__subtitle`, `__actions` | Eyebrow is optional (small teal label with a bar). |
| Card | `.jt-card` (`--flush`, `--sunken`, `--link`), `__title`, `__meta`, `__footer` | `.jt-grid` lays cards out; set `--jt-grid-min` to change the column width. |
| Button | `.jt-btn` + `--primary`, `--tertiary`, `--ghost`, `--ghost-danger`, `--danger`; sizes `--sm`, `--lg`; `--block`, `--icon`, `--link` (a text link that's a button, e.g. a row name that opens details) | Default is secondary (outlined). One primary per screen. Works on `<button>` and `<a>`. Add `.is-done` for a "Copied" state. Group with `.jt-btn-group`. |
| Input | `.jt-field` › `.jt-label`, `.jt-input` / `.jt-select` / `.jt-textarea`, `.jt-hint`, `.jt-error` | Errors: `aria-invalid="true"` on the control plus a `.jt-error` line. `.jt-input--search` adds a search icon, `.jt-textarea--code` a mono font. `.jt-form-grid` puts fields side by side. `.jt-check` for checkboxes and radios. |
| File drop zone | `.jt-drop` › `input[type=file]`, `__icon`, `__title`, `__hint`; states `.is-dragover`, `.is-filled` | Snippet below. |
| Table | `.jt-table-wrap` › `.jt-table` (`--compact`, `--striped`, `--stack`, `--grid`, `--admin` with `.jt-table-wrap--admin`, `tr.is-clickable`); `.jt-num` cells; `tr.is-selected`; `td.is-danger` / `is-warning` / `is-info` with a `.jt-cell__word` | Header sticks while scrolling. `--stack` turns rows into label/value lines on phones: give each `<td>` a `data-label`. `--grid` is a dense matrix whose header row and first column (`<th scope="row">`) stay put; a tinted cell always carries a word. Give a scrolling wrap `tabindex="0" role="region" aria-label`. |
| Tag | `.jt-tag` (`--outline`, `--pill`), group with `.jt-tags` | Neutral labels: category, where it lives. `--pill` is the Admin's rounded pill, e.g. a reseller in a table. |
| Badge | `.jt-badge` + `--info`, `--success`, `--warning`, `--danger`, `--brand` | Status: a dot plus a word. Never color alone. |
| Chip | `button.jt-chip[aria-pressed]` | Toggle filters. |
| Alert | `.jt-alert` + `--success`, `--warning`, `--danger`, `--neutral`; `__icon`, `__body`, `__title` | Default is info. Use `role="alert"` for errors, `role="status"` otherwise. |
| Dialog | `dialog.jt-dialog` › `form.jt-dialog__body` › `.jt-dialog__title`; backdrop uses `--jt-backdrop` | Open with `showModal()`. Use it for confirmations only. Snippet in `demo.html`. |
| Fieldset | `fieldset.jt-fieldset` › `legend.jt-label` + `.jt-check`s | A labeled group of checkboxes or radios. |
| White page | `<body class="jt jt--white">` | Admin-style pages (breadcrumbs, page head, Admin table) without the rail sit on white, as in the Admin. |
| Breadcrumbs | `nav.jt-crumbs` › `ol` › `li` (links; the last is `<span aria-current="page">`) | Across the top of every page in the Admin layout. Separator is drawn by the CSS. |
| Page head and divider | `.jt-pagehead` › `__icon`, `__title`, `__actions`; then `hr.jt-divider` | The Admin page title: icon, a short title, actions on the right, a rule below. No subtitle. Use under breadcrumbs. |
| App shell and rail | `.jt-shell` (`.is-collapsed`) › `nav.jt-rail` + `.jt-shell__main`; rail parts `__head`, `__title`, `__collapse`, `__search`, `__list`, `__item` (`.is-active` or `aria-current="page"`, `.is-drop`, `--quiet`), `__icon`, `__label`, `__count`, `__foot` | The Junction Admin layout: a charcoal left rail of sections. Collapses to icons; stacks on top on phones. Icons: link Material Symbols Outlined, as the Admin does. `.jt-shell__main` is white with 32px padding on its `.jt-page`, as in the Admin. Snippet in `demo.html`. |
| Tabs | `.jt-tabs[role=tablist]` › `button.jt-tab[role=tab][aria-selected]`, `__count`; panels `.jt-tabpanel[hidden]` | Snippet in `demo.html`. |
| Stat tile | `.jt-stats` › `.jt-stat` (`--success`, `--warning`, `--danger`), `__num`, `__label` | A count with a label, e.g. "12 need review". The label is the word; color is extra. |
| Extras | `.jt-note`, `.jt-kv` (a `<dl>`), `.jt-progress > span`, `.jt-empty`, `.jt-footer` | |
| Layout helpers | `.jt-stack` (`--sm`, `--lg`), `.jt-row` (`--between`, `--end`), `.jt-grid`, `.jt-spacer` | |
| Text helpers | `.jt-muted`, `.jt-small`, `.jt-mono`, `.jt-section-title`, `.jt-sr-only` | |

### File drop zone snippet

```html
<label class="jt-drop" data-drop>
  <input type="file" accept=".csv">
  <span class="jt-drop__icon" aria-hidden="true">↑</span>
  <p class="jt-drop__title">Canvas Gradebook CSV</p>
  <p class="jt-drop__hint">Drop a file here or click to choose</p>
</label>

<script>
document.querySelectorAll("[data-drop]").forEach((zone) => {
  const input = zone.querySelector("input[type=file]");
  const title = zone.querySelector(".jt-drop__title");
  ["dragenter", "dragover"].forEach((ev) => zone.addEventListener(ev, (e) => { e.preventDefault(); zone.classList.add("is-dragover"); }));
  ["dragleave", "drop"].forEach((ev) => zone.addEventListener(ev, () => zone.classList.remove("is-dragover")));
  zone.addEventListener("drop", (e) => { e.preventDefault(); input.files = e.dataTransfer.files; input.dispatchEvent(new Event("change")); });
  input.addEventListener("change", () => {
    if (!input.files.length) return;
    zone.classList.add("is-filled"); title.textContent = input.files[0].name;
    // read the file here, e.g. input.files[0].text().then(...)
  });
});
</script>
```

---

## Rules of thumb

- Title Case for any UI text that isn't a complete sentence: headings, buttons, labels, placeholders, column headers, tabs, badges ("New Data Pull", "Work in Progress", "Export CSV"). Lowercase short articles, conjunctions and prepositions (a, the, and, or, in, of, to) unless first or last. Complete sentences (hints, alert text, help, notes) stay in sentence case. Buttons are verbs ("Convert", "Export CSV").
- One `jt-btn--primary` per screen, for the main action.
- Status always has a word, not just a color.
- Teal text uses `--jt-accent-text`; plain `--jt-teal` is too light for text on white.
- Don't override component colors in a tool. If something's missing, add it to `tools.css` and bump the version.

## Changing the system

Edit `tools.css`, check `demo.html` in light and dark, bump the version on line 2, then publish (push to the GitHub Pages repo) and re-paste into any pasted copies you care about.
