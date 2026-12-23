# Archive Finished Content to Telegram

## Archive finished pieces, not batches

- Archive each finished piece of content whole, as it becomes ready to publish, and do not propose bulk migration or partial chunks as the default shape.

- Keep source files, work folders, previews and pilot files out of the queue, and include only finished outputs.

- Run the archive on the currently approved nightly budget with `~/workspace/telegram-storage/tgstore archive-finished --budget-mb 2500` and let the remainder continue the next night instead of pushing a large backlog through at once.

- Size the budget to fit the run window at the measured transfer rate, with margin for the file in progress, because a budget that needs longer than the window ends partial every night and wastes the interrupted upload. At roughly 0.4 MB per second, measured 2026-12-21, the approved 2.5 GB needs about 104 minutes while runs on 2026-12-22 and 2026-12-23 were cut off after about 80 minutes, so show that math and propose a smaller budget, and change the approved budget only after the user agrees.

- Preflight any approval or network access the unattended night run needs while the user is awake, because a run that waits on an approval card overnight archives nothing. Confirm the first night actually uploaded before you call the schedule working.

- Read `~/workspace/telegram-storage/README.md` before changing the queue, the budget or the schedule, because it records the current folders and limits.

- Keep the local file after archiving, because this archive is a cold backup and never the only copy of unpublished stock.

## Use the local tool safely

- Check the session first with `~/workspace/telegram-storage/tgstore status` and stop and report when it shows the account is not logged in.

- Rely on the built-in sha256 dedupe so an already archived file is not uploaded again, and treat a rerun as safe to resume an interrupted night.

- Wait out a FloodWait instead of retrying around it, and keep uploads sequential with their delay so the account is not rate limited.

- Schedule large backlogs across nights rather than promising a same-day finish.

- Verify a restore by its hash with `~/workspace/telegram-storage/tgstore download <sha256-prefix-or-name> --out <folder>` before you report the archived copy good.

- Rebuild a lost manifest from the channel with `~/workspace/telegram-storage/tgstore rebuild-manifest` and back the manifest up to the channel with `~/workspace/telegram-storage/tgstore backup-manifest`.

## Log in again when the session dies

- Keep credentials and the session outside the workspace with tight permissions, and never ask the user to paste an api hash, a login code or a two step password as chat text.

- Ask for credentials as an uploaded file and import it with `~/workspace/telegram-storage/tgstore import-credentials <file>`, which deletes the source file, without reading its contents yourself.

- Send a login QR only when the user is ready to scan it from inside the Telegram app under Settings, Devices, Link Desktop Device, because a phone camera scan only shows the token text and the QR expires in about 30 seconds.

- Offer the phone code route with `~/workspace/telegram-storage/tgstore login-phone` when QR scanning fails, and take any two step password only as an uploaded file that the tool reads once and deletes.

## Available connectors

- [Google Drive](/opt/hatch/connectors/google_drive/CONNECTOR.md) for the transit copy that render output lands in before it reaches local storage.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Keep hot stock that is ready to publish on local storage and use Drive only as render transit, so the slow cold archive never blocks publishing.

- Pilot one file through upload and download with a hash check before trusting a new archive route with a backlog.
