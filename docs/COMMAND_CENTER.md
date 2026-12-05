# Global Command Center (`Ctrl+K` / `Cmd+K`)

The **Global Command Center** (`Ctrl+K` on Windows/Linux or `Cmd+K` on macOS) is PACT OS's universal command palette and search interface. It lets users jump to any `/app` route, trigger quick-capture actions (creating tasks, goals, projects, or logging finance transactions), and search live user entities (tasks, goals, projects, and transactions) from a single keyboard-accessible modal.

This guide documents the pure TypeScript command registry, data contracts, and in-memory search & ranking engine in:

- [`src/lib/command-center/types.ts`](../src/lib/command-center/types.ts)
- [`src/lib/command-center/registry.ts`](../src/lib/command-center/registry.ts)
- [`src/lib/command-center/search.ts`](../src/lib/command-center/search.ts)
- [`tests/command-center.test.ts`](../tests/command-center.test.ts)

For keyboard shortcut bindings and focus behavior, see [Keyboard Shortcuts](./KEYBOARD_SHORTCUTS.md).

---

## 1. Command Data Model

All Command Center types are defined in [`src/lib/command-center/types.ts`](../src/lib/command-center/types.ts).

### `CommandCategory`

Every command and search result belongs to one of seven union categories:

```ts
export type CommandCategory =
  | 'quick_action'
  | 'navigation'
  | 'task'
  | 'goal'
  | 'project'
  | 'finance'
  | 'settings';
```

### `CommandItem`

`CommandItem` is the base contract for static commands registered in [`registry.ts`](../src/lib/command-center/registry.ts):

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `id` | `string` | Yes | Globally unique command identifier (e.g., `'action-create-task'`, `'nav-focus'`). |
| `title` | `string` | Yes | Primary label displayed in the palette and matched with highest search weight. |
| `subtitle` | `string` | No | Secondary descriptive text shown below the title and indexed for search. |
| `category` | `CommandCategory` | Yes | Determines grouping and display section. |
| `keywords` | `string[]` | No | Additional search aliases (e.g., `['pomodoro', 'timer', 'deep work']`). |
| `iconName` | `string` | Yes | Key in `ICON_MAP` ([`command-palette-modal.tsx`](../src/features/command-center/command-palette-modal.tsx)), such as `'CheckSquare'` or `'Timer'`. Mapped keys are `CheckSquare`, `Target`, `FolderKanban`, `LayoutDashboard`, `Calendar`, `Timer`, `Wallet`, `TrendingUp`, `ShieldAlert`, `Settings`, `ArrowDownRight`, `ArrowUpRight`, `BookOpen`, and `Repeat`. Any other name falls back to `Search`. |
| `shortcut` | `string` | No | Optional shortcut hint badge (e.g., `'C T'`, `'S F'`). |
| `href` | `string` | No | Target internal route for navigation commands (must start with `/app`). |
| `actionKey` | `'create_task' \| 'create_goal' \| 'create_project' \| 'log_expense' \| 'log_income' \| 'start_focus' \| 'navigate'` | No | Action identifier dispatched when the item is selected. |
| `metadata` | `Record<string, unknown>` | No | Optional extensible metadata payload. |

### `SearchResultItem` and `CommandGroup`

- **`SearchResultItem`** extends `CommandItem` with optional fields used primarily for dynamic entity results:
  - `entityId?: string` — Underlying database record ID.
  - `badgeText?: string` — Status or formatted currency badge text (e.g., `'PENDING'`, `'-₹1,499.00'`).
  - `badgeVariant?: 'gold' | 'blue' | 'emerald' | 'rose' | 'zinc'` — Visual badge color variant.
- **`CommandGroup`** represents a rendered section in the palette:
  - `id: CommandCategory`
  - `label: string`
  - `items: SearchResultItem[]`

### `EntitySearchPayload`

`EntitySearchPayload` defines the shape of live user records passed into the search engine:

- `tasks`: `{ id, title, status, priority, deadline_at }[]`
- `goals`: `{ id, title, status, target_date: string | null }[]`
- `projects`: `{ id, title, status, color_accent: string | null }[]`
- `transactions`: `{ id, description, type: 'income' | 'expense', amount_cents: number, transaction_date: string }[]`

---

## 2. Registering a New Command

Static commands live in [`src/lib/command-center/registry.ts`](../src/lib/command-center/registry.ts) across two arrays that are spread into `ALL_STATIC_COMMANDS`:

1. **`STATIC_QUICK_ACTIONS`** — Quick-capture and workflow launch commands (`category: 'quick_action'`), such as `Create Task` (`actionKey: 'create_task'`) or `Start Focus Session` (`href: '/app/focus'`, `actionKey: 'navigate'`).
2. **`STATIC_NAVIGATION_COMMANDS`** — Route navigation commands (`category: 'navigation'` or `'settings'`), each with `actionKey: 'navigate'` and an `href` starting with `/app`.

### Step-by-Step Walkthrough

1. Open [`src/lib/command-center/registry.ts`](../src/lib/command-center/registry.ts).
2. Choose `STATIC_NAVIGATION_COMMANDS` (for a page/route) or `STATIC_QUICK_ACTIONS` (for a quick action).
3. Add a `CommandItem` object with:
   - A unique `id` (never duplicated across `ALL_STATIC_COMMANDS`).
   - A clear `title`, `subtitle`, and relevant `keywords` so users can find it with natural terms.
   - An `iconName` that is a key in `ICON_MAP` ([`command-palette-modal.tsx`](../src/features/command-center/command-palette-modal.tsx))—mapped names are `CheckSquare`, `Target`, `FolderKanban`, `LayoutDashboard`, `Calendar`, `Timer`, `Wallet`, `TrendingUp`, `ShieldAlert`, `Settings`, `ArrowDownRight`, `ArrowUpRight`, `BookOpen`, and `Repeat`. Other Lucide names render the `Search` fallback icon.
   - `actionKey: 'navigate'` and an `href` starting with `/app` (for navigation entries), or one of the handled quick-action keys (`'create_task'`, `'create_goal'`, `'create_project'`, `'log_expense'`, `'log_income'`). Do not use `'start_focus'`; no handler runs for it. For focus, use `actionKey: 'navigate'` with `href: '/app/focus'`.
4. Run `node scratch/run-tests.mjs command-center` to verify registry integrity (no duplicate IDs and valid `/app` routes).

### Example: Adding a Navigation Command

```ts
// Inside STATIC_NAVIGATION_COMMANDS in src/lib/command-center/registry.ts
{
  id: 'nav-habits',
  title: 'Go to Habits',
  subtitle: 'Manage daily routines, streaks, and habit templates',
  category: 'navigation',
  keywords: ['habits', 'routines', 'streaks', 'daily'],
  iconName: 'Repeat',
  href: '/app/habits',
  actionKey: 'navigate',
}
```

> **Note:** Because `ALL_STATIC_COMMANDS` spreads `[...STATIC_QUICK_ACTIONS, ...STATIC_NAVIGATION_COMMANDS]`, any entry added to either array is automatically included in `searchCommandRegistry` and `filterAndGroupCommands`.

---

## 3. Search, Sanitization & Ranking Behavior

The pure search and ranking logic lives in [`src/lib/command-center/registry.ts`](../src/lib/command-center/registry.ts) (`sanitizeSearchQuery`, `searchCommandRegistry`) and [`src/lib/command-center/search.ts`](../src/lib/command-center/search.ts).

### Query Sanitization (`sanitizeSearchQuery`)

Before matching, `sanitizeSearchQuery(query)` normalizes raw user input:

1. Returns `''` if `query` is falsy.
2. Strips regex special characters (`[.*+?^${}()|[\]\\]`).
3. Trims leading/trailing whitespace and collapses internal whitespace runs (`\s+`) to a single space.
4. Converts to lowercase.
5. Clamps the string to a maximum of `100` characters.

### Relevance Scoring (`computeMatchScore`)

`computeMatchScore(item, query)` assigns a deterministic score to each candidate item. Conditions are evaluated in priority order using early returns (the first matching tier wins):

| Priority Tier | Condition | Score |
| :--- | :--- | :--- |
| Empty query | `!query` | `10` |
| Exact title | `item.title.toLowerCase() === query` | `100` |
| Title prefix | `item.title.toLowerCase().startsWith(query)` | `80` |
| Title substring | `item.title.toLowerCase().includes(query)` | `60` |
| Keyword match | Any `kw` in `item.keywords` where `kw.toLowerCase().includes(query)` or `query.includes(kw.toLowerCase())` | `50` |
| Subtitle substring | `(item.subtitle \|\| '').toLowerCase().includes(query)` | `40` |
| Category substring | `(item.category \|\| '').toLowerCase().includes(query)` | `30` |
| No match | None of the above | `0` |

Items with a score of `0` are excluded from search results.

### Empty-Query Behavior

When `filterAndGroupCommands({ query })` receives an empty sanitized query (`""`), it does not run scoring or include live entities. Instead, it returns two default groups:

1. `{ id: 'quick_action', label: 'Quick Actions', items: STATIC_QUICK_ACTIONS }`
2. `{ id: 'navigation', label: 'Navigation', items: ALL_STATIC_COMMANDS.filter((c) => c.category === 'navigation' || c.category === 'settings') }`

### Grouping, Limiting & Ordering (`filterAndGroupCommands`)

For non-empty queries, `filterAndGroupCommands(options: FilterOptions)`:

1. Combines `ALL_STATIC_COMMANDS` with mapped live entities (`options.entities ? mapEntitiesToSearchResults(options.entities) : []`).
2. Scores every candidate with `computeMatchScore(item, query)` and keeps items with `score > 0`.
3. Sorts all matched items by `score` descending (`b.score - a.score`).
4. Buckets items by `item.category`, capping each category at `maxPerGroup` (defaults to `6` when `options.maxPerGroup` is omitted).
5. Emits non-empty groups in the fixed `CATEGORY_ORDER` with labels from `CATEGORY_LABELS`:

| Order | Category ID | Group Label |
| :--- | :--- | :--- |
| 1 | `'quick_action'` | `'Quick Actions'` |
| 2 | `'navigation'` | `'Navigation'` |
| 3 | `'task'` | `'Tasks'` |
| 4 | `'goal'` | `'Goals'` |
| 5 | `'project'` | `'Projects'` |
| 6 | `'finance'` | `'Finance Ledger'` |
| 7 | `'settings'` | `'Settings & Tools'` |

### Keyboard Navigation Helpers

- `flattenCommandGroups(groups)` flattens all `CommandGroup.items` arrays into a single linear `SearchResultItem[]` list for index-based selection.
- `getNextSelectedIndex(currentIndex, direction, totalCount)` computes the next `'up'` or `'down'` index with wraparound (returning `0` when `totalCount <= 0`).

---

## 4. Dynamic Entity Mapping (`mapEntitiesToSearchResults`)

`mapEntitiesToSearchResults(entities: EntitySearchPayload)` converts live database records into uniform `SearchResultItem` entries:

| Entity Type | `id` Format | `category` | `href` | `badgeText` | `badgeVariant` |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Task** | `task-${t.id}` | `'task'` | `/app/tasks` | `t.status.toUpperCase()` | `'emerald'` (`completed`), `'rose'` (`missed`), `'gold'` (`urgent`/`high`), else `'zinc'` |
| **Goal** | `goal-${g.id}` | `'goal'` | `/app/goals` | `g.status.toUpperCase()` | `'gold'` (`active`), else `'zinc'` |
| **Project** | `project-${p.id}` | `'project'` | `/app/projects/${p.id}` | `p.status.toUpperCase()` | `'blue'` |
| **Transaction** | `tx-${tx.id}` | `'finance'` | `/app/finance` | `-${formattedAmount}` or `+${formattedAmount}` (via `formatCentsToCurrency(tx.amount_cents, 'INR')`) | `'rose'` (`expense`), `'emerald'` (`income`) |

---

## 5. Testing

Unit tests for the Command Center live in [`tests/command-center.test.ts`](../tests/command-center.test.ts). Run the suite directly with:

```bash
node scratch/run-tests.mjs command-center
```

The test suite verifies:
- Zero duplicate command IDs across `ALL_STATIC_COMMANDS`.
- Required fields and `actionKey` values on `STATIC_QUICK_ACTIONS`.
- Valid `/app` route prefixes and `actionKey: 'navigate'` on `STATIC_NAVIGATION_COMMANDS`.
- Query sanitization (`sanitizeSearchQuery`, `searchCommandRegistry`) and `computeMatchScore` scoring for exact title (`100`), title prefix (`80`), keyword (`50`), subtitle (`40`), and no-match (`0`) cases.
- `mapEntitiesToSearchResults` formatting for tasks, goals, projects, and `INR` transactions.
- `filterAndGroupCommands` empty-query defaults, cross-entity filtering, `maxPerGroup` limits, and zero-match handling.
- `flattenCommandGroups` and `getNextSelectedIndex` wraparound behavior.
