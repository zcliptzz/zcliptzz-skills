# Rolling Daily Limits for Social Publishing

## Treat daily limits as rolling windows

- Treat a platform daily publishing limit as a rolling 24 hour window unless that platform connector doc states a calendar reset.

- Before you schedule or publish a batch, count how many posts that account published in the trailing 24 hours and note the time of the oldest post in that window.

- Before you fire a batch or a retry, check whether another chat or session is already running posts for the same account, because the daily limit is shared across Pages and a parallel retry can duplicate a queued post or burn the quota the running session needs. Hold the parallel attempt and tell the user where the item sits in the running session instead.

- When the count is at or near the limit, defer the batch until the oldest post in the window ages past 24 hours instead of attempting the slot and burning approval cards.

- Check the reset rule for each platform in its connector doc before you assume a local midnight reset, and convert any stated reset time to the user timezone before you schedule the batch.

- When a 429 arrives, stop the batch for that account, record which posts were attempted and which were not, and resume only after capacity has rolled back, starting with the oldest deferred post.

- Do not offer a retry in a few minutes after a limit stops a batch that already scheduled several posts in the same session, because those successes still count in the trailing 24 hours and a temporary limit message does not mean a short wait clears it.

- State the count of successes already inside the window and offer the next session after the oldest of them ages past 24 hours instead, with a reminder set for that session so it is not left to memory.

- When the user orders a short retry anyway, state that window math first and then follow their order once, without presenting the short retry as likely to work.

## Clear a stale pending approval before a batch

- Note any approval card you already requested for that Page in this run that is still unanswered before you start the next post in the batch.

- When a card expires unanswered or a write is rejected as an equivalent write already running, stop the batch for that Page and do not attempt the remaining posts for that Page.

- Do not send the same write again while the first attempt is still pending, because a duplicate write is rejected and the remaining posts stay blocked behind it.

- Tell the user which post the stale card belongs to and ask them to approve it, decline it or clear it before you retry anything for that Page.

- Check the scheduled list for that Page before you retry, because the first attempt may already have scheduled the post.

- Stop requesting further cards in the run after two cards go unanswered, because later cards in the same run will also expire unseen.

- Resume only after the user clears the pending card and you have checked the scheduled list, starting with the blocked post.

## Space out scheduled batches

- Space scheduling attempts across a batch instead of sending many in a few minutes, because a burst can trigger a separate block even when the daily count is still below the limit.

- After a burst block, wait before any further scheduling on that account and check the scheduled list first, because some attempts in the burst may already have succeeded.

## Available connectors

- [Instagram](/opt/hatch/connectors/instagram/CONNECTOR.md) for publishing limits and scheduling reels.

- [Facebook](/opt/hatch/connectors/facebook_cli/CONNECTOR.md) for Page scheduling and scheduled post lists.

- Use muse.connector_search to find other connectors and muse.skill_search to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Move a deferred batch to a later slot when yesterday posts at the same time age out, rather than retrying the same slot while it is still inside the trailing 24 hours.
