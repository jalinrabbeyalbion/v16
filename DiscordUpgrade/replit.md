# Albion Online Discord Bot - O Rebanho

**Version**: 11.0.0 (v17 - Enhanced User Experience)  
**Last Updated**: October 3, 2025  
**Discord.py Version**: 2.6.3  
**Python Version**: 3.11.13

## Project Overview

Multi-functional Discord bot for Albion Online guilds with price checking, regear management, balance tracking, role selection, and multi-language support (9 languages).

## Recent Changes (v17)

### New Features & Improvements
1. ✅ **Role Removal Protection** - Users can no longer remove roles by double-clicking; must contact admin
2. ✅ **Improved Max Roles Message** - More detailed instructions about role limits and how to change roles
3. ✅ **Double Emoji Bug Fixed** - Buttons now display correctly ("⚔️ DPS" instead of "⚔️ ⚔️ DPS")
4. ✅ **Increased Attachments** - /regear-post now accepts 5 files (up from 3)
5. ✅ **Multa Permissions System** - New /multa-perms command for granular permission management
6. ✅ **Bot-Language Owner Only** - Command now restricted to server owner

### Verified Functionality
- ✅ Bot connects successfully to Discord
- ✅ All 19 slash commands synchronized and working (new: /multa-perms)
- ✅ Role selection buttons functioning with removal protection
- ✅ Multi-language documentation generation working
- ✅ Autocomplete cache built for 9 languages

## Project Structure

```
/
├── main.py                          # Main bot code (~2700 lines)
├── translations.json                # Translations for 9 languages
├── pyproject.toml                   # Python dependencies
├── CHANGELOG.md                     # Complete version history
├── role_selection_data.json         # Persistent role selection data
├── multa_permissions.json           # Multa permission grants
├── NotoSans*.ttf                    # Font files for multi-language support
└── replit.md                        # This file
```

## Key Features

### 1. Price Checking System
- Real-time Albion Online market data from albion-online-data.com API
- Autocomplete item search with fuzzy matching
- Multi-quality price comparison (2-5)
- Equivalent tier calculation (e.g., T4.1 = T5.0)
- Price table image generation with icons

### 2. Regear Management
- Role-based regear channels (DPS, Healer, Tank, Support, BM, Bomb)
- CTA thread management with date/time filtering
- Payment processing with balance integration
- Multi-file attachment support

### 3. Balance System
- Member balance tracking (in-memory)
- Add/remove/check/reset balance commands
- Leaderboard with pagination
- Negative balance = "Multado" role auto-assignment
- Transaction logging to dedicated channel

### 4. Role Selection
- Button-based role selection (max 2 roles per user)
- **Protected removal** - Users cannot remove roles by double-clicking
- Removal requires admin action (open ticket or contact admin)
- Persistent views (work after bot restart)
- Auto-created channel: 🎭select-your-role
- Roles: ⚔️ DPS, 💚 Healer, 🔵 Tank, 🟡 Support, 🐴 BM, 💣 Bomb

### 5. Multi-Language Support
- 9 languages: EN-US, PT-BR, ES-ES, DE-DE, FR-FR, RU-RU, ZH-CN, JA-JP, KO-KR
- Auto-generated documentation per language
- Custom fonts for Asian languages
- All bot responses translated

## Commands (19 Total)

### Everyone
- `/balance-check [member]` - Check balance
- `/lb` - Show leaderboard
- `/build-price <items> [quality]` - Check item prices
- `/how-to-use` - Generate documentation

### Admin/Manager O Rebanho
- `/set-log-money <channel>` - Set log channel
- `/balance-add <member> <amount>` - Add balance
- `/balance-remove <member> <amount>` - Remove balance
- `/regear-pay <member>` - Process regear payment
- `/cta-open <date> <time>` - Open CTA threads
- `/cta-close [date] [time]` - Close CTA threads
- `/multa-add <member> <amount> <reason>` - Apply fine (requires permission via /multa-perms)
- `/multa-remove <member> <amount> <reason>` - Remove fine (requires permission via /multa-perms)
- `/multa-perms <subcommand>` - Manage multa permissions (NEW in v17)
  - `add-member <member>` - Grant multa permissions to member
  - `add-role <role>` - Grant multa permissions to role
  - `remove-member <member>` - Revoke multa permissions from member
  - `remove-role <role>` - Revoke multa permissions from role
  - `list` - Show all members/roles with multa permissions
- `/setup-roles` - Setup role selection channel

### Role Members
- `/regear-post <role> <topic> [arquivo1-5]` - Post regear request (now supports 5 attachments)

### Server Owner
- `/bot-language` - Select bot language (Owner only - changed in v17)
- `/bot-install` - Install all bot infrastructure
- `/bot-delete` - Delete all bot infrastructure
- `/balance-reset` - Reset all balances (irreversible)

## Environment Variables

### Required
- `DISCORD_BOT_TOKEN` - Discord bot token (configured in Replit Secrets)

### Optional
- `SESSION_SECRET` - Session secret for security

## Technical Details

### Dependencies
- `discord-py==2.6.3` - Discord API wrapper
- `aiohttp==3.12.15` - Async HTTP client
- `pillow==11.3.0` - Image processing for price tables

### Data Persistence
- `role_selection_data.json` - Stores role selection message/channel IDs
- `multa_permissions.json` - Stores member/role IDs authorized to use multa commands
- In-memory balances (reset on bot restart)

### Performance
- ThreadPoolExecutor for image generation
- Autocomplete cache pre-built on startup
- Async/await throughout for non-blocking operations

## Known Issues

### None! All critical bugs fixed in v16 ✅

## User Preferences

- **Language**: Multi-language support via `/bot-language`
- **Workflow**: Single workflow "Discord Bot" running `python main.py`
- **Auto-setup**: Bot auto-creates role selection channel on startup

## Maintenance Notes

### Role Names MUST Match
The role names in `ROLE_EMOJI_MAPPING` MUST exactly match the roles created in the server:
```python
ROLE_EMOJI_MAPPING = {
    "⚔️": "⚔️ DPS",      # NOT just "DPS"
    "💚": "💚 Healer",   # NOT just "Healer"
    # etc...
}
```

### Interaction Timeouts
Long-running interactions MUST defer immediately:
```python
async def callback(self, interaction):
    await interaction.response.defer(ephemeral=True)
    # ... do heavy work ...
    await interaction.followup.send(...)  # NOT interaction.response.send_message()
```

### Translation Keys
All user-facing messages use `T("key_name")` function. New features require new translation keys in `translations.json` for all 9 languages.

## Version History

- **v17** (11.0.0) - Enhanced UX (role removal protection, more attachments, multa permissions)
- **v16** (10.0.0) - Critical bug fixes (role selection, interaction timeout)
- **v15** (9.0.0) - Button-based role selection
- **v14** (8.0.0) - Use existing server roles
- **v13** (7.0.0+) - Auto role selection, /how-to-use
- **v12** (5.0.0) - More item suggestions, balance-reset
- **v11** (4.0.0) - Simplified regear-pay
- **v10** (3.0.0) - Redesigned regear-pay, autocomplete, suggestions

See `CHANGELOG.md` for complete history.
