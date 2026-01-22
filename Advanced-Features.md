# Advanced Features

EasyTV includes several advanced features for power users: clone instances, episode exporting, and auto-created smart playlists.

---

## Clone Feature

Create multiple EasyTV instances with completely independent settings. Each clone is a separate addon that shares the core code but maintains its own configuration.

### Why Clone?

| Use Case | Main EasyTV | Clone |
|----------|-------------|-------|
| **Different content** | All shows | Only comedies |
| **Different modes** | Browse mode | Random playlist |
| **Different users** | Adult content | Kids-only content |
| **Different rooms** | Living room setup | Bedroom setup |

### Creating a Clone

1. Go to **Settings → Advanced → Tools**
2. Click **Create EasyTV copy...**
3. Enter a name for the clone (e.g., "Kids TV", "Comedies")
4. EasyTV creates a new addon with the name you specified
5. A prompt offers to restart Kodi (recommended)

### What Gets Created

A new addon appears in **Add-ons → Program add-ons**:
- Named "EasyTV - [Your Name]" (e.g., "EasyTV - Kids TV")
- Completely separate settings
- Uses the same background service data
- Can be added to your home screen independently

### Clone Settings

Each clone has its own:
- Launch behavior (Browse vs Random vs Ask)
- Show filter (which shows to include)
- Smart playlist selection
- Random-order shows list
- Browse mode appearance
- Random playlist configuration
- All playback settings

### Clone Limitations

Clones share:
- The core EasyTV code
- The background service's show/episode data
- Duration cache

Clones do NOT affect:
- Each other's settings
- The main EasyTV addon's settings

### Updating Clones

When you update EasyTV (install a new version), clones need to be updated too:

1. Launch a clone after updating the main addon
2. EasyTV detects the version mismatch
3. A dialog appears: "EasyTV has updated and this clone is now out of date"
4. Click **Yes** to update
5. Restart Kodi when prompted

The update process:
- Preserves all clone settings
- Updates only the code files
- Takes just a few seconds

### Removing a Clone

1. Go to **Settings → Add-ons → My add-ons → Program add-ons**
2. Find the clone (e.g., "EasyTV - Kids TV")
3. Click **Uninstall**

This removes only the clone, not the main EasyTV addon.

---

## Episode Exporter

Copy your "next episode" files to another location — perfect for offline viewing on trips, transferring to a portable device, or backup.

### How It Works

1. Select episodes in Browse Mode
2. Choose export location
3. EasyTV copies the video files

### Using the Exporter

#### From Browse Mode

1. Open Browse Mode (episode list)
2. Enable **Multi-Select** from the context menu
3. Select the episodes you want to export
4. Open context menu → **Export Selection**
5. Choose a destination folder
6. Files are copied

#### From Settings

1. Go to **Settings → Advanced → Tools**
2. Click **Export episodes to folder...**
3. This exports ALL current next episodes (one per show)

### Export Details

- Copies the actual video files (not shortcuts)
- Preserves original filenames
- Shows progress during transfer
- Reports any failures at the end

### Use Cases

| Scenario | Workflow |
|----------|----------|
| **Trip preparation** | Export a few episodes from multiple shows |
| **Device transfer** | Export to USB drive, copy to tablet |
| **Backup** | Periodically export next episodes to NAS |
| **Sharing** | Export specific episodes for someone |

### Limitations

- Only exports video files, not subtitles or extras
- Large files take time to copy
- Destination needs enough free space
- Network destinations may be slow

---

## Auto-Created Smart Playlists

EasyTV can automatically maintain five smart playlists for use by other addons or skin widgets.

### Enabling Auto-Playlists

1. Go to **Settings → Advanced → Background Service**
2. Enable **Auto-create 'Next Episodes' playlists**

### Created Playlists

| Playlist | Filename | Contents |
|----------|----------|----------|
| **All Shows** | `EasyTV - All Shows.xsp` | Every show with an on-deck episode |
| **Continue Watching** | `EasyTV - Continue Watching.xsp` | Shows mid-season (episode 2+) |
| **Start Fresh** | `EasyTV - Start Fresh.xsp` | Shows at season start (episode 1) |
| **Show Premieres** | `EasyTV - Show Premieres.xsp` | Shows at S01E01 (brand new shows) |
| **Season Premieres** | `EasyTV - Season Premieres.xsp` | Shows at S02E01+ (new season of existing show) |

### Location

Playlists are created in:
```
special://profile/playlists/video/
```

### How Categorization Works

Shows are categorized by their **next episode**:

| Next Episode | Playlists |
|--------------|-----------|
| S01E01 | All Shows, Start Fresh, **Show Premieres** |
| S02E01, S03E01... | All Shows, Start Fresh, **Season Premieres** |
| S01E02, S01E03, S02E05... | All Shows, **Continue Watching** |

The premiere playlists help you find:
- **Show Premieres** — Brand new shows you haven't started yet
- **Season Premieres** — New seasons of shows you've already watched

### Automatic Updates

As you watch, shows move between playlists:

```
You're at S01E01 → All Shows + Start Fresh + Show Premieres
        ↓ (watch S01E01)
You're at S01E02 → All Shows + Continue Watching
        ↓ (watch all of season 1)
You're at S02E01 → All Shows + Start Fresh + Season Premieres
        ↓ (watch S02E01)
You're at S02E02 → All Shows + Continue Watching
        ↓ (finish the series)
No more episodes → Removed from all playlists
```

### Using with Other Addons

#### Skin Widgets

Most Kodi skins support widgets on the home screen. You can create widgets for:
- **Continue Watching** — Shows you're in the middle of
- **Start Fresh** — Shows ready to start a new season
- **Show Premieres** — Brand new shows to discover
- **Season Premieres** — New seasons waiting for you
- **All Shows** — Everything EasyTV is tracking

Configure your skin's widget to use an EasyTV playlist as its source.

#### PseudoTV Live

If you use PseudoTV Live for virtual TV channels:
1. Enable EasyTV's auto-playlists
2. Create a channel from an EasyTV playlist
3. The channel automatically has your tracked episodes

#### Other Smart Playlists

You can use EasyTV playlists as criteria in your own smart playlists:
- Create a playlist with rule: "Playlist is EasyTV - Continue Watching"
- Combine with other rules (genre, year, etc.)

### Playlist XML Structure

The playlists use a special format that identifies shows by their numeric ID and filename:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<smartplaylist type="episodes">
    <n>EasyTV - All Shows</n>
    <match>one</match>
    <!--42--><rule field="filename" operator="is"><value>Breaking.Bad.S02E06.mkv</value></rule>
    <!--156--><rule field="filename" operator="is"><value>The.Office.S04E02.mkv</value></rule>
</smartplaylist>
```

Each show has a comment tag with its numeric ID for identification, followed by a filename rule.

### Plugin Content Support

EasyTV's auto-playlists work with plugin-based libraries like **Jellyfin**, **Emby**, and **Plex**. For plugin content, the full plugin URL is used instead of a simple filename:

```xml
<!--42--><rule field="filename" operator="is"><value>plugin://plugin.video.jellyfin/...</value></rule>
```

This happens automatically — no configuration needed.

### Special Characters

Filenames with special characters (`&`, `<`, `>`) are automatically escaped to ensure valid XML:

```xml
<!-- "Pam & Tommy" becomes: -->
<value>Pam &amp; Tommy.S01E05.mkv</value>
```

### Performance Note

When enabled, EasyTV updates these playlists whenever episode tracking changes:
- After you watch something
- After library updates
- After service startup

The writes are batched for efficiency, but if you have a very large library, you may want to keep this disabled unless actively using the playlists.

---

## Debug Logging

For troubleshooting issues, EasyTV can write detailed logs.

### Enabling Debug Logging

1. Go to **Settings → Advanced → Debugging**
2. Enable **Enable debug logging**

### Log Location

EasyTV writes to a **separate log file** (not Kodi's main log):

| Platform | Path |
|----------|------|
| **Windows** | `%APPDATA%\Kodi\userdata\addon_data\script.easytv\logs\easytv.log` |
| **Linux** | `~/.kodi/userdata/addon_data/script.easytv/logs/easytv.log` |
| **macOS** | `~/Library/Application Support/Kodi/userdata/addon_data/script.easytv/logs/easytv.log` |
| **LibreELEC** | `/storage/.kodi/userdata/addon_data/script.easytv/logs/easytv.log` |
| **OSMC** | `/home/osmc/.kodi/userdata/addon_data/script.easytv/logs/easytv.log` |

### What Gets Logged

| Level | Content | Always Logged |
|-------|---------|---------------|
| **ERROR** | Operation failures, exceptions | Yes (Kodi + EasyTV log) |
| **WARNING** | Recoverable issues | Yes (Kodi + EasyTV log) |
| **INFO** | Lifecycle events (start, stop) | Yes (Kodi + EasyTV log) |
| **DEBUG** | Detailed diagnostics | Only when debug enabled (EasyTV log only) |

### Using Logs for Troubleshooting

1. Enable debug logging
2. Reproduce the issue
3. Open the log file
4. Look for ERROR or WARNING entries near the time of the issue
5. Share relevant log sections when reporting bugs

### Log Format

```
2025-01-21 12:34:56 [EasyTV.service] INFO: Service started, version=1.2.0
2025-01-21 12:34:57 [EasyTV.data] DEBUG: Fetching shows, count=47
2025-01-21 12:34:58 [EasyTV.playback] INFO: Playlist created, items=5
```

Each line includes:
- Timestamp
- Module (service, data, playback, ui)
- Level (INFO, DEBUG, WARNING, ERROR)
- Message with structured data

---

## Keyboard Shortcuts Summary

| Key | Context | Action |
|-----|---------|--------|
| **Enter** | Browse Mode | Play selected episode |
| **C** | Anywhere | Open context menu |
| **Backspace** | Browse Mode | Close EasyTV |
| **Esc** | Browse Mode | Close EasyTV |

---

## Related Pages

- **[Installation](Installation)** — Initial setup
- **[Settings Reference](Settings-Reference)** — All settings explained
- **[Troubleshooting](Troubleshooting-and-FAQ)** — Common issues
- **[Smart Playlist Integration](Smart-Playlist-Integration)** — Using playlists for filtering
