# Set up X API access

Sign in once to save bookmarks and likes on your computer. You can then
search them offline. Sign-in grants read access by default.

## Before you start

- Use macOS or Linux with Python 3.9 or later and SQLite FTS5.
- Run the commands from the installed `x-bookmarks` directory, next to
  [SKILL.md](../SKILL.md). Ask your agent for the path if you need it.
- Check [X API pricing](https://docs.x.com/x-api/getting-started/pricing)
  and your app's spending limit. Syncing can cost money.

The script stores your archive outside the project. Keep the archive,
OAuth tokens, and authorization codes private.

## Sign in

1. Create a dedicated app in the [X Developer Console](https://console.x.com).
2. Under user authentication, enable OAuth 2.0 for a native app.
3. Set the callback URL to `http://127.0.0.1:8765/callback`.
4. Replace `YOUR_CLIENT_ID` with the **OAuth 2.0 Client ID**.
   You can leave the client secret and API key in the console.

   ```sh
   python3 scripts/x-bookmarks.py auth --client-id "YOUR_CLIENT_ID"
   ```

5. Check that the consent page requests read access, then approve.
   The terminal should print `Signed in with read-only scopes.`

## Sync and search

For a small first sync, fetch up to 10 bookmarks and 10 likes.
The limit applies to posts of each kind. It does not cap the cost.

```sh
python3 scripts/x-bookmarks.py sync --max 10
```

Check the saved counts and search the local archive. Replace the example
with words from a post you saved.

```sh
python3 scripts/x-bookmarks.py status
python3 scripts/x-bookmarks.py search-saved "product launch"
```

Use `sync` for recent saves. If the first sync stopped at the limit,
older posts can still be missing. Use `sync --all` to fetch the full
history available from X. Check the cost first.

## Enable bookmark removal

Skip this section if you only want to read or search.
Removing a bookmark on X leaves the local copy intact.

1. Sign in again with permission to change bookmarks.

   ```sh
   python3 scripts/x-bookmarks.py auth --write
   ```

2. Check that the consent page adds only bookmark changes, then approve.
3. Ask your agent to [preview the removal plan](../SKILL.md#clear-bookmarks-from-x).
   The agent refreshes your bookmarks first, which can cost money.
4. Review the plan. Approve it only if you want to remove those bookmarks from X.

To return to read-only access, run `python3 scripts/x-bookmarks.py auth`.

<details>
<summary>Preview a removal plan yourself</summary>

Refresh your bookmarks and print the plan. The refresh uses the X API.

```sh
python3 scripts/x-bookmarks.py sync bookmark --force
python3 scripts/x-bookmarks.py clear
```

Only run the confirmation command the script prints if you want to remove
the bookmarks in that plan.

</details>

## If setup fails

- If the consent page fails, check the **OAuth 2.0 Client ID** and the exact
  callback URL in [Sign in](#sign-in).
- For `client-not-enrolled` or `client-forbidden`, check the app's API access
  in the developer console.
- If a search misses older posts, [check how much you synced](#sync-and-search).
