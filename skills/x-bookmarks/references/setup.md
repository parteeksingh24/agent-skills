# Set up X API access

Use Python 3.9 or later with SQLite FTS5 on macOS or Linux. Run the commands
from the installed `x-bookmarks` directory, next to `SKILL.md`. Ask your
agent for that directory if you are unsure where it installed the skill.

The script stores a local copy of your bookmarks and likes outside the project.
Removing a bookmark on X keeps the archived copy. Keep the archive and the
OAuth tokens private. [Check X API pricing](https://docs.x.com/x-api/getting-started/pricing) before syncing.

1. Create a dedicated app in the [X Developer Console](https://console.x.com).
2. Under user authentication, enable OAuth 2.0 for a native app.
3. Set the callback URL to `http://127.0.0.1:8765/callback`.
4. Copy the **OAuth 2.0 Client ID**. The script needs no client secret or API key.
5. Check your app's access and spending limit before you make API calls.
6. Run the following command with your client ID.

   ```bash
   python3 scripts/x-bookmarks.py auth --client-id "YOUR_CLIENT_ID"
   ```

7. Check that the consent page requests read access, then approve.
8. Run `python3 scripts/x-bookmarks.py sync` to fetch recent saves.
   For a full sync, use `sync --all`. Both commands can spend API credits.
9. Run `python3 scripts/x-bookmarks.py status` to check the local archive.

## Enable bookmark removal

1. If your sign-in is read-only, run this command. The new sign-in replaces
   the read-only one, and running plain `auth` later puts the read-only one
   back.

   ```bash
   python3 scripts/x-bookmarks.py auth --write
   ```

2. Check that the consent page adds only bookmark changes, then approve.
3. Ask your agent to clear your bookmarks.
4. Approve the plan if you want those bookmarks removed.

To clear bookmarks yourself, run `sync bookmark --force` and then `clear`
with the same script. Review the plan before running the command it prints.
Removed bookmarks stay searchable in your local copy.

## If setup fails

- If the consent page fails, check the **OAuth 2.0 Client ID** and the exact
  callback URL.
- For `client-not-enrolled` or `client-forbidden`, check API access for
  your app in the developer console.
- Keep tokens and authorization codes out of error reports.
