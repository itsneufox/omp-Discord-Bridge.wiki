# Queues and rate limits

## Current outbound behavior

| Setting or behavior | Value |
| --- | --- |
| REST queue capacity | 8,192 tasks per bot, including deferred and active work |
| Scheduling | Blocked buckets wait; ready buckets can proceed |
| Ordering | Older queued tasks are considered first when a bucket becomes ready |
| Rate-limit safety buffer | 250 ms added to Discord's reset or retry delay |
| HTTP 429 attempts | Up to 3 rejected attempts per queued task |
| Network deadline | 20 seconds for each HTTP exchange, including connection setup and response handling |
| Connection reuse | Reuse the HTTP connection; reopen after more than 15 seconds idle or when the server closes it |
| Configuration | Queue capacity, retry count and timing constants are compiled in |

A task normally makes one REST request. Some operations have multiple steps;
for example, sending a direct message may first create a DM channel. Waiting
for a known bucket reset does not consume a retry attempt.

## How rate limits work

The bridge reads `X-RateLimit-Bucket`, `X-RateLimit-Remaining` and
`X-RateLimit-Reset-After` from responses. Once a bucket is exhausted, it postpones
matching work until the reset deadline. Channel, guild and webhook identifiers
keep independent resources separate even when Discord uses the same bucket hash.

For HTTP 429, the bridge reads `Retry-After` and the JSON `retry_after` field.
A global limit pauses all outbound REST work handled by this scheduler. A bucket
limit allows unrelated ready buckets to continue. Deferred tasks keep their
queue position. A rejected request can be retried; a completed task is removed.

Discord supplies the rate limits. There is no server setting to raise Discord's
allowance. Changing the compiled queue capacity only changes how much pending
work can be retained.

## Full queues and failures

At capacity, newly submitted tasks are rejected. Accepted older tasks remain in
the queue. The server logs `Discord REST queue limit reached; request dropped`,
with repeated overflow warnings suppressed until the queue has recovered.
Check a native's return value as well as its completion callback or action error.

Ambiguous network failures are not automatically resent: Discord may already
have accepted a message before the connection failed. This avoids duplicate sends.
The next request establishes a new connection. Stopping the bot interrupts
rate-limit waits and discards pending work; an active network exchange may take
until its deadline to finish.

## Diagnosing delayed messages

Record when Discord sent the command, when the Pawn callback ran, when the script
queued its reply, and when that reply appeared in Discord. This distinguishes
incoming-event delays from outbound delivery delays.

Incoming gateway events use a separate queue from REST requests. Check the server
log for REST failures, overflow warnings and gateway reconnects. Sustained traffic
can still build a backlog if requests arrive faster than Discord permits them.
For busy chat relays, batch lines or reduce unnecessary sends. Restarting clears
pending work but does not establish what caused the delay.

## Comparison with the original connector

The queue capacity now matches DCC's 8,192 entries. Bucket-aware scheduling and
connection reuse serve the same purpose as in the original connector. The bridge
has its own retry rules and network deadline; compatibility does not mean every
internal behavior is identical.
