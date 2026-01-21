# Smart Playlist Examples

Ready-to-use smart playlist files for common filtering scenarios. Copy the XML code or download the `.xsp` files directly.

---

## How to Use These Examples

### Option 1: Copy the XML

1. Copy the XML code from the example
2. Open a text editor (Notepad, VS Code, etc.)
3. Paste the code
4. Save as `filename.xsp` (not `.txt`)
5. Move the file to your Kodi playlists folder:
   - **Windows:** `%APPDATA%\Kodi\userdata\playlists\video\`
   - **Linux:** `~/.kodi/userdata/playlists/video/`
   - **macOS:** `~/Library/Application Support/Kodi/userdata/playlists/video/`
   - **LibreELEC/OSMC:** `/storage/.kodi/userdata/playlists/video/`

### Option 2: Download the File

Download links are provided for each example. Save directly to your playlists folder.

### After Adding Playlists

1. Restart Kodi (or go to Videos → Playlists to verify)
2. In EasyTV settings, select the playlist for filtering

---

## TV Show Playlists

### Comedy Shows Only

Filter to only comedy and sitcom content.

**Use with:** EasyTV show filter for light entertainment viewing

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<smartplaylist type="tvshows">
    <name>Comedy Shows Only</name>
    <match>one</match>
    <rule field="genre" operator="is">
        <value>Comedy</value>
    </rule>
    <rule field="genre" operator="is">
        <value>Sitcom</value>
    </rule>
</smartplaylist>
```

📥 **Download:** [Comedy-Shows-Only.xsp](https://raw.githubusercontent.com/Rouzax/script.easytv/main/docs/smart-playlists/Comedy-Shows-Only.xsp)

---

### Drama and Thriller Shows

Serious content for focused viewing.

**Use with:** EasyTV show filter when you want engaging content

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<smartplaylist type="tvshows">
    <name>Drama and Thriller Shows</name>
    <match>one</match>
    <rule field="genre" operator="is">
        <value>Drama</value>
    </rule>
    <rule field="genre" operator="is">
        <value>Thriller</value>
    </rule>
    <rule field="genre" operator="is">
        <value>Crime</value>
    </rule>
</smartplaylist>
```

📥 **Download:** [Drama-Thriller-Shows.xsp](https://raw.githubusercontent.com/Rouzax/script.easytv/main/docs/smart-playlists/Drama-Thriller-Shows.xsp)

---

### Animated Shows

All animated content — cartoons, anime, etc.

**Use with:** Random-order shows setting for shuffle-friendly viewing

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<smartplaylist type="tvshows">
    <name>Animated Shows</name>
    <match>one</match>
    <rule field="genre" operator="is">
        <value>Animation</value>
    </rule>
    <rule field="genre" operator="is">
        <value>Anime</value>
    </rule>
    <rule field="genre" operator="contains">
        <value>Cartoon</value>
    </rule>
</smartplaylist>
```

📥 **Download:** [Animated-Shows.xsp](https://raw.githubusercontent.com/Rouzax/script.easytv/main/docs/smart-playlists/Animated-Shows.xsp)

---

### Documentary Series

Educational and documentary content.

**Use with:** EasyTV show filter for learning sessions

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<smartplaylist type="tvshows">
    <name>Documentary Series</name>
    <match>one</match>
    <rule field="genre" operator="is">
        <value>Documentary</value>
    </rule>
    <rule field="genre" operator="contains">
        <value>Docuseries</value>
    </rule>
</smartplaylist>
```

📥 **Download:** [Documentary-Series.xsp](https://raw.githubusercontent.com/Rouzax/script.easytv/main/docs/smart-playlists/Documentary-Series.xsp)

---

### Shows Still Running

Only shows that are still producing new episodes.

**Use with:** Keep up with active series only

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<smartplaylist type="tvshows">
    <name>Currently Running Shows</name>
    <match>all</match>
    <rule field="status" operator="is">
        <value>Continuing</value>
    </rule>
</smartplaylist>
```

📥 **Download:** [Currently-Running-Shows.xsp](https://raw.githubusercontent.com/Rouzax/script.easytv/main/docs/smart-playlists/Currently-Running-Shows.xsp)

---

### Recently Added Shows

Shows added to your library in the last 30 days.

**Use with:** Discover new additions to your library

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<smartplaylist type="tvshows">
    <name>Recently Added Shows</name>
    <match>all</match>
    <rule field="dateadded" operator="inthelast">
        <value>30 days</value>
    </rule>
</smartplaylist>
```

📥 **Download:** [Recently-Added-Shows.xsp](https://raw.githubusercontent.com/Rouzax/script.easytv/main/docs/smart-playlists/Recently-Added-Shows.xsp)

---

### Shows from Specific Networks

Example: HBO and Netflix originals.

**Use with:** Watch content from your favorite networks

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<smartplaylist type="tvshows">
    <name>HBO and Netflix Shows</name>
    <match>one</match>
    <rule field="studio" operator="contains">
        <value>HBO</value>
    </rule>
    <rule field="studio" operator="contains">
        <value>Netflix</value>
    </rule>
</smartplaylist>
```

📥 **Download:** [HBO-Netflix-Shows.xsp](https://raw.githubusercontent.com/Rouzax/script.easytv/main/docs/smart-playlists/HBO-Netflix-Shows.xsp)

---

## Movie Playlists

### 80s and 90s Movies

Nostalgic content from two classic decades.

**Use with:** EasyTV movie filter for retro movie nights

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<smartplaylist type="movies">
    <name>80s and 90s Movies</name>
    <match>all</match>
    <rule field="year" operator="greaterthan">
        <value>1979</value>
    </rule>
    <rule field="year" operator="lessthan">
        <value>2000</value>
    </rule>
</smartplaylist>
```

📥 **Download:** [80s-90s-Movies.xsp](https://raw.githubusercontent.com/Rouzax/script.easytv/main/docs/smart-playlists/80s-90s-Movies.xsp)

---

### Action and Adventure Movies

High-energy content.

**Use with:** EasyTV movie filter for exciting viewing

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<smartplaylist type="movies">
    <name>Action Adventure Movies</name>
    <match>one</match>
    <rule field="genre" operator="is">
        <value>Action</value>
    </rule>
    <rule field="genre" operator="is">
        <value>Adventure</value>
    </rule>
</smartplaylist>
```

📥 **Download:** [Action-Adventure-Movies.xsp](https://raw.githubusercontent.com/Rouzax/script.easytv/main/docs/smart-playlists/Action-Adventure-Movies.xsp)

---

### Highly Rated Movies

Movies with user rating of 7 or higher.

**Use with:** Only watch quality content

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<smartplaylist type="movies">
    <name>Highly Rated Movies</name>
    <match>all</match>
    <rule field="rating" operator="greaterthan">
        <value>6.9</value>
    </rule>
</smartplaylist>
```

📥 **Download:** [Highly-Rated-Movies.xsp](https://raw.githubusercontent.com/Rouzax/script.easytv/main/docs/smart-playlists/Highly-Rated-Movies.xsp)

---

### Short Movies (Under 100 Minutes)

Quick watches for limited time.

**Use with:** EasyTV movie filter for shorter sessions

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<smartplaylist type="movies">
    <name>Short Movies Under 100min</name>
    <match>all</match>
    <rule field="time" operator="lessthan">
        <value>100</value>
    </rule>
</smartplaylist>
```

📥 **Download:** [Short-Movies.xsp](https://raw.githubusercontent.com/Rouzax/script.easytv/main/docs/smart-playlists/Short-Movies.xsp)

---

### Family Friendly Movies

PG and G rated content.

**Use with:** Safe viewing when kids are around

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<smartplaylist type="movies">
    <name>Family Friendly Movies</name>
    <match>one</match>
    <rule field="mpaa" operator="contains">
        <value>G</value>
    </rule>
    <rule field="mpaa" operator="contains">
        <value>PG</value>
    </rule>
    <rule field="mpaa" operator="doesnotcontain">
        <value>PG-13</value>
    </rule>
</smartplaylist>
```

📥 **Download:** [Family-Friendly-Movies.xsp](https://raw.githubusercontent.com/Rouzax/script.easytv/main/docs/smart-playlists/Family-Friendly-Movies.xsp)

---

### Comedy Movies (No Horror)

Light entertainment, explicitly excluding scary content.

**Use with:** Relaxed viewing without surprises

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<smartplaylist type="movies">
    <name>Comedy Movies No Horror</name>
    <match>all</match>
    <rule field="genre" operator="is">
        <value>Comedy</value>
    </rule>
    <rule field="genre" operator="isnot">
        <value>Horror</value>
    </rule>
</smartplaylist>
```

📥 **Download:** [Comedy-Movies-No-Horror.xsp](https://raw.githubusercontent.com/Rouzax/script.easytv/main/docs/smart-playlists/Comedy-Movies-No-Horror.xsp)

---

### Recently Added Movies

Movies added in the last 30 days.

**Use with:** Catch up on new additions

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<smartplaylist type="movies">
    <name>Recently Added Movies</name>
    <match>all</match>
    <rule field="dateadded" operator="inthelast">
        <value>30 days</value>
    </rule>
</smartplaylist>
```

📥 **Download:** [Recently-Added-Movies.xsp](https://raw.githubusercontent.com/Rouzax/script.easytv/main/docs/smart-playlists/Recently-Added-Movies.xsp)

---

### Sci-Fi and Fantasy Movies

Genre blend for imaginative content.

**Use with:** Escapist viewing sessions

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<smartplaylist type="movies">
    <name>SciFi and Fantasy Movies</name>
    <match>one</match>
    <rule field="genre" operator="is">
        <value>Science Fiction</value>
    </rule>
    <rule field="genre" operator="is">
        <value>Sci-Fi</value>
    </rule>
    <rule field="genre" operator="is">
        <value>Fantasy</value>
    </rule>
</smartplaylist>
```

📥 **Download:** [SciFi-Fantasy-Movies.xsp](https://raw.githubusercontent.com/Rouzax/script.easytv/main/docs/smart-playlists/SciFi-Fantasy-Movies.xsp)

---

## Advanced Examples

### Using Custom Tags

If you've added custom tags to your library, you can filter by them:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<smartplaylist type="tvshows">
    <name>My Favorites</name>
    <match>all</match>
    <rule field="tag" operator="is">
        <value>Favorite</value>
    </rule>
</smartplaylist>
```

**Tip:** Add tags in Kodi by editing a show's info and using the "Tags" field.

---

### Excluding Specific Shows

Include a genre but exclude specific titles:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<smartplaylist type="tvshows">
    <name>Comedy Without Certain Shows</name>
    <match>all</match>
    <rule field="genre" operator="is">
        <value>Comedy</value>
    </rule>
    <rule field="title" operator="isnot">
        <value>The Office</value>
    </rule>
    <rule field="title" operator="isnot">
        <value>Friends</value>
    </rule>
</smartplaylist>
```

---

### Combining Year and Genre

Movies from a specific era in a specific genre:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<smartplaylist type="movies">
    <name>Classic Horror 1970-1989</name>
    <match>all</match>
    <rule field="genre" operator="is">
        <value>Horror</value>
    </rule>
    <rule field="year" operator="greaterthan">
        <value>1969</value>
    </rule>
    <rule field="year" operator="lessthan">
        <value>1990</value>
    </rule>
</smartplaylist>
```

---

### Multiple Studios (OR Logic)

Content from multiple networks:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<smartplaylist type="tvshows">
    <name>Premium Cable Shows</name>
    <match>one</match>
    <rule field="studio" operator="contains">
        <value>HBO</value>
    </rule>
    <rule field="studio" operator="contains">
        <value>Showtime</value>
    </rule>
    <rule field="studio" operator="contains">
        <value>AMC</value>
    </rule>
    <rule field="studio" operator="contains">
        <value>FX</value>
    </rule>
</smartplaylist>
```

---

## Combining with EasyTV Settings

These playlists become even more powerful when combined with EasyTV's built-in filters:

| Playlist | + EasyTV Setting | Result |
|----------|------------------|--------|
| Comedy Shows | Duration max: 30 min | Quick comedy episodes |
| Action Movies | Highly Rated playlist | Quality action only |
| Documentary | Premieres: Off | Only continue started docs |
| Animation | Random-order shows | Shuffle-friendly cartoons |
| Recently Added | Unwatched only | New content queue |

---

## Related Pages

- **[Smart Playlist Integration](Smart-Playlist-Integration)** — How filtering works
- **[Settings Reference](Settings-Reference)** — All EasyTV settings
- **[Random-Order Shows](Random-Order-Shows)** — Shuffle-friendly content
- **[Advanced Features](Advanced-Features#clone-feature)** — Create themed EasyTV instances
