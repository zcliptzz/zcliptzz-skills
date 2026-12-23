# Keep a Local Service and Tunnel Alive

## Keep the frequent check fast and bounded

- Put the whole health check in one idempotent script and run it with one `muse.exec` call, and decide from its compact status line. Extra file reads, directory probes and separate verification calls consume the same budget as the check and can time out a run whose health steps already succeeded.

- Budget the fast path well under both the schedule interval and the run time limit, and cap every network call inside it, with a short `--max-time` on each `curl` and a connect timeout on `ssh`.

- Take a nonblocking lock at the start of the script and exit quietly at once when another run already holds it, because a check that queues behind the previous run starts already behind.

- Close the lock file descriptor in any daemon the script starts, so a long lived server or tunnel process does not inherit the lock and turn every later check into a silent no-op.

- Print one compact status line from the script covering the local check, the public check, whether the public address changed and any pending link sync, and decide from that line instead of re-reading files the script already compared.

## Restart only what is actually down

- Probe the local service first and start it only when the probe fails, then probe the public address and restart the tunnel only when that probe fails after a small number of retries.

- Check that a recorded process id still belongs to your tunnel process before you trust it or kill it, by reading its command line, because a reused id can point at an unrelated process.

- Write the new public address to its file only after the new address answers successfully, and kill an unverified tunnel instead of publishing its address, so link syncs never point at a dead address.

- Leave the recorded address untouched when recovery fails, and report what failed, what you tried and what you need, rather than retrying in a loop inside the same run.

## Keep slow link syncs out of the fast path

- Compare the active public address with the last synced address for every sync target inside the script and skip every sync step, including a scripted pages push, when they all match. Do not run a sync step just because the job body lists it in sequence.

- Treat an asynchronous edit, such as updating a Space or page that points at the tunnel, as fire and record rather than wait and confirm, because a builder that is still starting when the run budget ends marks a healthy check incomplete and leaves the recorded link stale.

- Record the pending sync with the address and the time you fired it, check that record on the next run, and do not fire the same edit again while one for the same address is still pending.

- Mark the sync done only after a later check confirms the link shows the new address. Replace a pending record when the address has changed again, and clear one that is older than two schedule intervals with no confirmation before firing once more.

- Bound a scripted sync, such as a pages push, with `timeout`, and let the next scheduled run retry it instead of retrying repeatedly inside a run that is already near its budget.

## Fix a check that keeps timing out

- Read the timestamps and the last completed step in the run reports before you change anything, and name which step consumed the budget, because healthy steps followed by a timeout point at waiting or tool call overhead rather than at the service.

- Split the slow step out of the frequent check instead of lengthening the interval or raising retries, and keep the frequent run to probing, restarting and recording.

- Show the user the exact schedule or job body change you propose and wait for their yes before you apply it, since a watchdog job usually carries their standing instructions.

- Treat repeated timeouts where the local and public checks returned success as the trigger to propose that split in the same report, rather than reporting the link healthy and waiting for a later review. A healthy address does not certify a check that keeps exhausting its budget.

- Verify the fix over several runs, including one where the tunnel address actually changes, before you call the watchdog healthy.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Prefer a stable address, such as a named tunnel or a permanent redirect page you control, when the provider offers one, because every address change forces a sync that a frequent check then has to carry.

- Move a deterministic check that needs no judgement into a hook or a supervised service when the runtime supports it, and keep the scheduled agent run for reporting failures the script cannot recover from.
