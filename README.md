🌐 **English** | [한국어 (Korean)](README.ko.md)

# Silly-CloudFix ☁️

> **A single-plugin SillyTavern Server Plugin to import public JanitorAI · JannyAI characters and linked lorebooks cleanly without editing SillyTavern core**

When SillyTavern's built-in **Cloud Import** is blocked or stripped by Cloudflare, **Silly-CloudFix** intercepts only JanitorAI / JannyAI URLs and UUIDs at the server layer—downloading clean character cards, validated static PNG avatars, and deduplicated linked public lorebooks from a single folder under `plugins/`.

### Highlights
- **Zero Core Modifications**: Uses Express `Router.prototype.use` pre-splicing, so `git pull` updates on SillyTavern never cause merge conflicts.
- **Instant UI Sync (`F5` Not Required)**: Includes a zero-install virtual extension (`silly-cloudfix-sync` / `client-sync.js`) that refreshes World Info dropdowns and character lorebook icons immediately after import.
- **Strict Avatar Validation & Clean PNG Conversion**: Rejects truncated JPEGs/WebPs, corrupt CRCs, HTML error pages, and APNG frames before conversion; re-encodes to clean static PNGs instead of silently falling back to `ai4.png`.
- **Lorebook Integrity & Non-Destructive Naming**: Compares normalized lorebook contents semantically—reusing identical files and saving edited/different lorebooks as `Name (2)`, `Name (3)`.
- **Domain Attribution Cleanup (`janitorai.com` & `jani.com`)**: Automatically strips trailing `created by ... on janitorai.com` and `created by ... on jani.com` watermarks from card fields (`description`, `personality`, `scenario`, `first_mes`, `mes_example`, and `alternate_greetings`).
- **Built-in Web UI & Diagnostics**: Manage token status, test Supabase auto-refresh, parse cookies locally, and save `token.json` directly at `/api/plugins/silly-cloudfix/`.

---

## 🚀 Installation & Initial Setup (4 Steps)

### Step 1. Enable Server Plugins in `config.yaml`
Open `config.yaml` in your SillyTavern root directory and set `enableServerPlugins` to `true`:

```yaml
# config.yaml
enableServerPlugins: true   # Change false -> true
```

> [!IMPORTANT]
> SillyTavern completely skips the `plugins/` folder unless `enableServerPlugins: true` is enabled.

---

### Step 2. Install into `plugins/`
SillyTavern's built-in **Install Extension** UI is for client extensions (`extensions/`) only. **Silly-CloudFix must be installed inside `plugins/`**:

| Method | Instructions |
| :--- | :--- |
| **Git Clone (Recommended)** | Open a terminal in `SillyTavern/plugins` and run:<br>`git clone https://github.com/jjffdd1100-star/Silly-CloudFix.git` |
| **Manual ZIP Download** | Click `Code` → `Download ZIP`, extract, rename the folder to `Silly-CloudFix`, and copy it into `SillyTavern/plugins/` |

---

### Step 3. Restart the SillyTavern Server (Required)
Server plugins are loaded on server startup, not browser refresh (`F5`):
1. Completely close your running SillyTavern terminal/console window.
2. Start SillyTavern again and verify `[Silly-CloudFix] Initializing plugin...` appears in the console.

---

### Step 4. Extract & Save Your JanitorAI Token

#### ① Copy Cookie / Auth Headers from Browser
1. Log in to [janitorai.com](https://janitorai.com) in your desktop browser.
2. Press **`F12`** to open DevTools and switch to the **`Network`** tab.
3. Click any character or press **`F5`** to refresh.
4. Click a UUID-shaped request entry (e.g. `3f8a1c4d-e729-40b2-9156-...`).
5. Under **`Headers` → `Request Headers`**, copy the **`Cookie:`** value (or the whole Request Headers block).

#### ② Save Token (Choose Method A or B)
- **Method A · One-Click Save via Built-in Web UI (Recommended)**
  1. While SillyTavern is running, open *(adjust port if needed)*:
     `http://127.0.0.1:8000/api/plugins/silly-cloudfix/`
  2. Check plugin/token diagnostics at the top, paste your copied text into the box.
  3. Click **[🔑 Extract Token]** → **[💾 Save Directly to SillyTavern]** to write `token.json` immediately *(no restart needed)*.

- **Method B · Offline Local Extractor (`extractor.html`)**
  1. Double-click `SillyTavern/plugins/Silly-CloudFix/extractor.html`.
  2. Paste → **[🔑 Extract Token]**, then copy or download `token.json` to `SillyTavern/plugins/Silly-CloudFix/token.json`:

```json
{
  "janitor_refresh_token": "YOUR_REFRESH_TOKEN",
  "janitor_key": "YOUR_JWT_ACCESS_TOKEN"
}
```

> [!TIP]
> - When `janitor_refresh_token` is saved, the plugin automatically refreshes expired JWT tokens via Supabase (protected by a refresh mutex) and updates `token.json` atomically.
> - Do **NOT** click **Log out** in the browser where you copied the cookie—that immediately revokes your refresh token. Simply close the tab after copying.
> - Both `extractor.html` and the built-in `/api/plugins/silly-cloudfix/` parser extract tokens 100% locally.

---

## 🎮 Usage

### 1. Import Characters & Lorebooks
1. Click the top **Cloud Icon (Import Character from External URL)** in SillyTavern.
2. Paste one or multiple lines of `https://janitorai.com/characters/...` or `https://jannyai.com/characters/...` URLs.
3. Wait for the import to save the character card, static PNG avatar, and all linked public lorebooks.

### 2. Automatic World Info Refresh & Duplicate Protection
- **Instant Dropdown Refresh**: Immediately after import completes, both the primary lorebook and any additional linked public lorebooks appear in World Info dropdowns and character lorebook bindings without pressing `F5`.
- **Semantic Comparison & Safe Versioning (`(2)`, `(3)`)**:
  - If an identical lorebook already exists in `worlds/`, it reuses the existing file.
  - If an existing file has different or user-edited entries, a numbered copy (`Name (2)`, `Name (3)`) is saved instead of overwriting your edits.

> [!NOTE]
> You do not need to click SillyTavern's built-in **[Import Card Lorebook]** button afterward—that overwrites the same filename from the single embedded PNG snapshot, whereas **Silly-CloudFix** has already written the primary and all extra public lorebooks safely.

---

## 🔄 Updating (`git pull` / ZIP)

- **Git Clone**: Run `git pull` inside `SillyTavern/plugins/Silly-CloudFix` (back up `token.json` first if local edits conflict), then **restart SillyTavern**. *(Auto-update runs at boot if `enableServerPluginsAutoUpdate: true` in `config.yaml`.)*
- **ZIP**: Extract and overwrite `SillyTavern/plugins/Silly-CloudFix/` while **preserving your existing `token.json`**, then **restart SillyTavern**.

---

## 📋 Compatibility & Scope

### ✅ Supported
- **Complete Card V2 Metadata Mapping**: Imports character description, first message, deduplicated alternate greetings, scenario, raw creator notes HTML, creator profile URL, version URL, emoji-cleaned tags, and `extensions.janitor_id`. Strips stacked `created by ... on janitorai.com` and `created by ... on jani.com` footers cleanly across all text fields.
- **Avatar Integrity Guard & Per-UUID Queue**: Verifies JPEG (`SOS`/`EOI`), WebP RIFF, and PNG chunk CRCs, strips APNG frames and stale embedded card metadata chunks, and re-encodes static PNGs. Concurrent imports of the same UUID are serialized safely.
- **Independent Multi-Lorebook Storage**: Validates JSON schemas and entry counts before saving each linked public lorebook; malformed or empty books are skipped cleanly without leaving half-written files or failing the character card.
- **Seamless Coexistence**: Handles `janitorai.com`, `jannyai.com`, and `_character` UUIDs; unknown `404` bare UUIDs automatically fall through via `next()` to SillyTavern's default handlers (e.g. Pygmalion).

### ❌ Not Supported
- **Private Character Definitions / Private Lorebooks**: Hidden creator definitions and non-public lorebooks are omitted by upstream API; only public fields (`first_mes`, `alternate_greetings`, `creator_notes`) can be imported.
- **Deleted Characters Cached Only on JannyAI**: When the upstream character is deleted and JannyAI only hosts a cached page behind Cloudflare Turnstile, download the card manually using JannyAI's **`Download Card (.png)`** button instead.

---

## 📁 Folder Structure

```text
SillyTavern/
├── config.yaml
└── plugins/
    └── Silly-CloudFix/
        ├── index.js            # Express route interceptor, Supabase token refresh, lorebook saver & web UI server
        ├── client-sync.js      # Virtual auto-sync script (refreshes WI dropdowns right after import)
        ├── extractor.html      # Dual-mode cookie/token parser (standalone file & /api/plugins/silly-cloudfix/)
        ├── package.json
        ├── token.example.json  # Template
        ├── token.json          # Local credentials (gitignored, auto-created on first run)
        ├── README.md           # English documentation
        └── README.ko.md        # Korean documentation
```

---

## ❓ FAQ

**Q. Nothing happens when importing JanitorAI links.**  
Confirm `enableServerPlugins: true` is set in `config.yaml`, the folder path is `SillyTavern/plugins/Silly-CloudFix/` (NOT `extensions/`), and you restarted SillyTavern after installation.

**Q. Where is the built-in status & diagnostics page?**  
Visit `http://127.0.0.1:8000/api/plugins/silly-cloudfix/` while SillyTavern is running to check token expiration, recent errors, test token refresh, and save cookies directly.

**Q. Why does only one lorebook auto-bind directly inside the character card?**  
SillyTavern's Character Card V2 spec supports a single primary `extensions.world` binding. Additional public lorebooks from that creator are also saved under `worlds/` and synced to your World Info dropdowns immediately so you can attach them as auxiliary lorebooks or enable them globally.
