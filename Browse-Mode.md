# Browse Mode

Browse Mode displays all your TV shows with their next episode ready to play. You're in control — scan the list, pick what you're in the mood for, and start watching.

```
┌─────────────────────────────────────────────────────────────────────┐
│                        EasyTV Episode List                          │
├─────────────────────────────────────────────────────────────────────┤
│  Breaking Bad          S02E03 - Bit by a Dead Bee      2 days ago   │
│  The Office            S04E01 - Fun Run                5 days ago   │
│  Better Call Saul      S01E01 - Uno                    ← New Show   │
│  Parks and Recreation  S03E12 - Eagleton               1 week ago   │
│  ...                                                                │
└─────────────────────────────────────────────────────────────────────┘
```

---

## How It Works

1. **EasyTV scans your library** — The background service identifies the next episode for every show
2. **Opens the episode list** — Shows appear sorted by your preference (default: last watched)
3. **Select a show** — Click to immediately start playing that episode
4. **List updates** — After watching, the list refreshes with your new next episode

---

## View Styles

EasyTV offers three visual layouts. Change via **Settings → Browse Mode → Appearance → View style**.

### Standard

The default list view with episode details:

| Element | Description |
|---------|-------------|
| Show name | TV show title |
| Episode info | Season, episode number, title |
| Last watched | Days since you last watched this show |

Best for: Quick navigation, detailed information at a glance.

### Posters

A visual grid showing show poster artwork:

| Element | Description |
|---------|-------------|
| Poster art | Show's poster image from your library |
| Episode overlay | Season/episode number displayed on the poster |
| Progress indicator | Visual indicator of watch progress |

Best for: Visual browsing, recognizing shows by artwork.

### Big Screen

Large artwork optimized for 10-foot viewing:

| Element | Description |
|---------|-------------|
| Large poster | Prominent show artwork |
| Episode details | Full episode information in large text |
| Plot summary | Episode description when available |

Best for: Living room viewing from a distance, remote control navigation.

---

## Sorting Options

Control how shows are ordered. Change via **Settings → Browse Mode → Sorting**.

| Sort Method | Description | Use Case |
|-------------|-------------|----------|
| **Last Watched** | Most recently watched shows first | Continue what you were watching |
| **Show Name** | Alphabetical order | Finding a specific show |
| **# Unwatched Episodes** | Shows with most unwatched episodes first | Binge-worthy shows |
| **# Watched Episodes** | Shows you've watched most first | Your favorites |
| **Season** | Grouped by which season you're on | See progress across shows |

### Reverse Sort Order

Enable **Reverse sort order** to flip the direction:
- Last Watched: Oldest first instead of newest
- Show Name: Z-A instead of A-Z
- Episode counts: Fewest first instead of most

### Article Handling

EasyTV intelligently handles leading articles when sorting by name:
- "The Office" sorts under "O" (not "T")
- "A Series of Unfortunate Events" sorts under "S"
- Supports articles in multiple languages (English, Spanish, German, French, etc.)

---

## Context Menu

Press `C` on keyboard or the menu button on your remote to open the context menu.

### Available Actions

| Action | Description |
|--------|-------------|
| **Multi-Select (on/off)** | Toggle selection mode for batch operations |
| **Play Selection** | Play all selected episodes (or current if none selected) |
| **Play From Here** | Play current episode and all below it |
| **Export Selection** | Copy selected episode files to a folder |
| **Mark as Watched** | Mark selected episodes as watched |
| **Update Library** | Trigger a Kodi library scan |
| **Refresh List** | Reload the episode list from the service |

---

## Multi-Select Mode

Multi-select lets you work with multiple episodes at once.

### Enabling Multi-Select

1. Open the context menu (`C` or menu button)
2. Select **Multi-Select (on)**
3. The mode indicator changes

### Using Multi-Select

- **Click an episode** — Toggles its selection (highlighted)
- **Click again** — Deselects it
- **Navigate** — Move through the list without changing selection

### Actions in Multi-Select

With episodes selected:

| Action | Result |
|--------|--------|
| **Play Selection** | Plays all selected episodes as a playlist |
| **Export Selection** | Copies all selected episode files |
| **Mark as Watched** | Marks all selected as watched |

### Exiting Multi-Select

1. Open context menu
2. Select **Multi-Select (off)**
3. All selections are cleared

---

## Play From Here

A quick way to play everything from your current position to the end of the list.

**How it works:**
1. Navigate to a show in the list
2. Open context menu → **Play From Here**
3. EasyTV creates a playlist starting with that episode
4. All episodes below it in the list are added

**Use case:** You've sorted by "Last Watched" and want to catch up on several shows in order.

---

## Return After Playback

By default, EasyTV returns to the episode list after you finish watching. This lets you quickly pick your next show.

**To disable:** Settings → Browse Mode → Appearance → **Return to EasyTV after playback** → Off

When disabled, playback ends at your previous Kodi location (home screen, etc.).

---

## Filtering Shows

Control which shows appear in Browse Mode.

### Using the Show Filter

1. Go to **Settings → Shows → Show Filter**
2. Enable **Use only selected shows**
3. Choose your **Selection method**:

| Method | Description |
|--------|-------------|
| **Pick shows manually** | Opens a dialog to select specific shows |
| **Use a smart playlist** | Filters based on a Kodi smart playlist |

### Manual Selection

1. Select **Pick shows manually**
2. Click **Select shows...**
3. Check/uncheck shows to include
4. Click **Save**

### Smart Playlist Selection

1. Select **Use a smart playlist**
2. Choose **Ask each time** or **Use default**
3. If using default, click **Choose playlist file...** to select a `.xsp` file

See [Smart Playlist Integration](Smart-Playlist-Integration) for creating filter playlists.

---

## Episode Options

### Series Premieres

**Include series premieres** controls whether S01E01 appears for shows you haven't started.

| Setting | Behavior |
|---------|----------|
| **On** | Shows you haven't started appear with S01E01 |
| **Off** | Only shows you've already begun watching appear |

### Season Premieres

**Include season premieres** controls whether SxxE01 episodes appear.

| Setting | Behavior |
|---------|----------|
| **On** | New seasons appear when you reach them |
| **Off** | Only shows mid-season appear (you must manually start new seasons) |

> **Example:** You finished Season 1 of Breaking Bad. With season premieres enabled, S02E01 appears. With it disabled, Breaking Bad disappears until you manually watch S02E01.

---

## Episode Duration Filter

Filter shows by typical episode length.

1. Go to **Settings → Shows → Episode Duration**
2. Enable **Enable duration filter**
3. Set **Minimum episode length** (0 = no minimum)
4. Set **Maximum episode length** (0 = no maximum)

**Examples:**
- Quick viewing session: Max 30 minutes
- Feature-length episodes: Min 40 minutes
- Standard sitcoms: Min 20, Max 30 minutes

> **Note:** Duration is calculated as the median across all episodes in a show. Shows without duration metadata are excluded when the filter is active.

---

## Hiding Random-Order Shows

If you've configured [Random-Order Shows](Random-Order-Shows), you can hide them from Browse Mode.

**Settings → Browse Mode → Appearance → Hide random-order shows**

When enabled:
- Random-order shows don't appear in the episode list
- They still appear in random playlists
- Useful if you only want to watch these shows via shuffle

---

## Performance Options

For large libraries or low-power devices:

### Limit Shows Displayed

1. Go to **Settings → Browse Mode → Performance**
2. Enable **Limit shows displayed**
3. Set **Maximum shows** (1-30)

This caps how many shows load in the list, improving responsiveness.

### Other Tips

- Use **Standard** view style (lighter than Posters)
- Sort by **Last Watched** (faster than episode count sorts)
- Keep your library well-maintained (remove duplicates, fix metadata)

---

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| **Enter** | Play selected episode |
| **C** | Open context menu |
| **Backspace** / **Esc** | Close EasyTV |
| **Arrow keys** | Navigate list |

---

## Related Pages

- **[Random Playlist Mode](Random-Playlist-Mode)** — The other way to watch
- **[Settings Reference](Settings-Reference)** — All Browse Mode settings
- **[Smart Playlist Integration](Smart-Playlist-Integration)** — Advanced filtering
- **[Random-Order Shows](Random-Order-Shows)** — Shuffle-friendly configuration
