# CLAUDE.md

Guidance for Claude Code in this repository. It tracks the 5-hour and weekly plan limits of several Claude accounts, says which to use so the least weekly allowance goes to waste, and switches Claude Code between saved logins. `README.md` is the user-facing description.

## Files

- `tracker.py`: everything that isn't the page. `poll` (run every 3 minutes by the systemd user timer `claude-usage.timer`), `status`, `switch`, `auto`, `name`, `open`, `page`. Python 3, standard library only.
- `dashboard.html`: the page's template. `tracker.py` fills its `/*DATA*/null` with the readings and writes `~/.local/state/claude-usage/dashboard.html`. Edit the template, then run `python3 tracker.py page` to rebuild the page.
- `install.sh` / `uninstall.sh`: the timer and the `claude-usage` and `claude-switch` commands in `~/.local/bin`. The installed command is a symlink to `tracker.py`, so edits take effect at once.
- `screenshot.png`: shown in the README, account names blurred.

## State (outside the repo, never commit it)

`~/.local/state/claude-usage/`: `log.jsonl` (readings), `accounts.json` (names), `logins/` (saved logins, mode 0600, **these are credentials**), `notified.json`, `refused.json` (429s, per account), `switched.json`, `settings.json`. The repo is public: no emails, tokens or account names in code, docs or screenshots.

## How it works, and what to be careful of

- Usage comes from `https://api.anthropic.com/api/oauth/usage` with the access token in `~/.claude/.credentials.json` (the numbers `/usage` shows; asking costs none of the limit). Only a login whose access token is still valid can be read. **Never refresh a token ourselves**: that replaces the refresh token Claude Code holds and logs it out.
- The endpoint and the credentials file's layout are Claude Code's own and undocumented, so a Claude Code update may change them.
- Switching writes a saved login over `~/.claude/.credentials.json` and the account over `oauthAccount` in `~/.claude.json`. Running sessions reload the credentials file when it changes. After a switch, an old session may write its own login back; `hold_switch` puts the switch back for 10 minutes.
- Which account to use (`pick`, `best_of`): of those with room now, the highest weekly percent still to use per hour before its week resets. It sticks to the logged-in account unless another is 1.5 times as pressing (`STICKY`). `claude-switch best` skips that and goes to the most pressing (`summary['top']`).
- Notifications fire once as a limit crosses 95% and once at 100% (`WARN_AT`), per window. The reset time comes back with a different fraction of a second on every reading, so any "same window" test must round it (see `notify`).
- The reset times, the accounts' colours (one per account, the same on the cards, clocks and charts) and the clocks (24-hour face with noon at the top; week face from Monday) are in `dashboard.html`.

## Checking changes

There are no tests. For the page, rebuild it and look at it in both colour schemes, for example with headless Chrome (`google-chrome --headless=new --screenshot=...`, `--blink-settings=preferredColorScheme=1` for light). For `notify` and the picking, drive the functions with made-up readings in a temporary `HOME` rather than touching the real state or sending real notifications.

## Style

Comments are plain-English sentences that say why. Commit messages say what changed and why.
