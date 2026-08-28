# Geoblocking

Restricts a stream to listeners in specific countries. Included in all streaming
plans at no extra cost. Supported on HLS.

## Configuration

Streams → *stream* → **Configuration** tab → under **Listener Authentication**,
click **Geoblocking** → choose a mode and countries → **Save Stream**.

## Modes

| Mode | Behaviour |
| --- | --- |
| Only allow listeners from these countries (**allow list**) | Listeners from every other country are blocked |
| Block listeners from these countries (**deny list**) | Listeners from every other country are allowed |

## Timing

Changes apply **immediately to new listeners**. Listeners already mid-session are
not disconnected — they are filtered on their next connection.

This matters when geoblocking is being applied to stop an in-progress problem:
expect existing sessions to drain rather than cut off.

## Related

For rules more granular than country — per-user tokens, subscription tiers,
time limits — use Custom Listener Authentication instead. The two can be combined;
both live under the same Listener Authentication section of the Configuration tab.
