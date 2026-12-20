# Node.js Fintech Fan-Out: Host Playback Position Keeps Express Review Clients Converging

Designate one host, publish its playback position on an interval, and have clients adjust gradually toward it. For a fintech dashboard streaming payment-terminal status, give the shared replay view its own clock. Live device status and the position of a historical review have different delivery needs.

Short answer: use Express to accept complete host snapshots, let followers approach the latest position gradually, and explicitly appoint a replacement when the host leaves. At fan-out, distinguish a replaceable cursor update from a device transition that belongs in the history. A newer cursor can supersede an intermediate cursor; it cannot repair missing device history.

Ship weekly. Through a revenue-per-hour lens, the useful question is how much customer-visible behavior a week of infrastructure work buys. Outsource the undifferentiated transport when its delivery contract fits. Keep the rules for who controls the replay and what viewers see in application code.

## How should Express clients follow the host playback position?

Consider a proposed review of terminal status history. A host starts at 42 seconds while two viewers begin at 38 and 44 seconds. These are synthetic example positions, not production measurements. The interface needs both viewers to approach the host without a hard seek on every update. Meanwhile, the live dashboard still needs to present current device status without smoothing away a meaningful transition. Combining those two streams under one vague requirement to deliver everything makes the implementation harder to assess: a cursor is replaceable state, while the underlying history needs a separately defined recovery path.

That distinction changes the choice.

For the cursor, accept a complete snapshot and an increasing sequence number. Repeating the same publication must not advance it twice. An older publication must not replace a newer one. Those are application rules; neither an HTTP success response nor the existence of a realtime channel proves that every viewer has applied the state.

The build-log angle here is acceptance behavior: define what a reviewer should see after duplicates, delayed updates, and a host departure before selecting transport. It gives a solo founder something concrete to inspect during a weekly release. It also limits scope. This note implements the shared review cursor, not a financial ledger or a durable device-event archive.

## The smallest Express experiment

Use a Node.js runtime with built-in fetch. Install `express`, `@types/express`, and `tsx`, save this as `replay.ts`, and run `npx tsx replay.ts`. The process starts an Express server on loopback, a synthetic host, and two following clients. Stop it with Ctrl-C.

The host publishes every 1,000 milliseconds. Followers poll every 250 milliseconds and close one quarter of the remaining position error per successful poll. These values are experiment settings. They do not promise a synchronization tolerance or a delivery service level.

```ts
import express from "express";
import { performance } from "node:perf_hooks";

type Snapshot = {
  replay: string;
  host: string;
  sequence: number;
  position: number;
};

const app = express();
app.use(express.json());
const replay = "terminal-review-7";
const host = "review-lead";
let latest: Snapshot = { replay, host, sequence: 0, position: 42 };

app.post("/position", (req, res) => {
  const next = req.body as Partial<Snapshot> | null;
  if (
    !next || next.replay !== replay || next.host !== host ||
    !Number.isSafeInteger(next.sequence) ||
    Number(next.sequence) < 1 ||
    typeof next.position !== "number" ||
    !Number.isFinite(next.position) || next.position < 0
  ) {
    res.status(400).json({ error: "Invalid host snapshot" });
    return;
  }
  if (next.sequence! > latest.sequence) {
    latest = {
      replay, host, sequence: next.sequence!, position: next.position
    };
  }
  res.json(latest);
});

app.get("/position", (_req, res) => {
  res.set("Cache-Control", "no-store").json(latest);
});

app.listen(3000, "127.0.0.1", () => {
  const url = "http://127.0.0.1:3000/position";
  const started = performance.now();
  let sequence = 0;
  let publishing = false;
  const clients = [
    { name: "reviewer-a", position: 38, sequence: 0, busy: false },
    { name: "reviewer-b", position: 44, sequence: 0, busy: false }
  ];

  async function read(response: Response): Promise<Snapshot> {
    if (!response.ok) {
      throw new Error(`${response.status}: ${await response.text()}`);
    }
    return await response.json() as Snapshot;
  }

  setInterval(async () => {
    if (publishing) return;
    publishing = true;
    const snapshot: Snapshot = {
      replay, host, sequence: ++sequence,
      position: 42 + (performance.now() - started) / 1000
    };
    try {
      await read(await fetch(url, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(snapshot),
        signal: AbortSignal.timeout(2000)
      }));
    } catch (error) {
      console.error("Host publish failed", error);
    } finally {
      publishing = false;
    }
  }, 1000);

  for (const client of clients) {
    setInterval(async () => {
      if (client.busy) return;
      client.busy = true;
      try {
        const snapshot = await read(await fetch(url, {
          method: "GET", signal: AbortSignal.timeout(2000)
        }));
        if (snapshot.sequence < client.sequence) return;
        client.sequence = snapshot.sequence;
        client.position += (snapshot.position - client.position) * 0.25;
        console.log(client.name, client.position.toFixed(2));
      } catch (error) {
        console.error(client.name, error);
      } finally {
        client.busy = false;
      }
    }, 250);
  }
});
```

Notice the asymmetry. A repeated publication cannot replace the accepted snapshot because replacement requires a higher sequence. A follower can consume the same snapshot several times because its rendering still has distance to close. Rejecting equal sequences in that follower loop would accidentally stop gradual adjustment between publications. The in-flight guards prevent overlapping requests within each loop; request timeouts eventually release those guards.

There is a deliberate compromise here. The follower approaches the last published position, without extrapolating a moving clock between publications. A continuously advancing host therefore leaves some lag. Polling adds more. Use this example to inspect authority and gradual convergence, then define an acceptable drift before adapting it to media playback. It establishes no audiovisual synchronization accuracy.

The host string is also demonstration data, not authentication. Keep the experiment on loopback. An exposed publisher must bind host authority to an authenticated participant and replay membership. A body containing `review-lead` proves neither.

## Compare transports against the acceptance cases

Before choosing a service, write down three observable checks: an old cursor cannot replace a newer cursor; a reconnecting viewer can obtain the current cursor; and a departed host cannot continue controlling a newly assigned session. The local example covers the first check and reading current state while the process is running. Host replacement and recovery across server restarts require additional application work.

| Candidate | Reason to consider it | Boundary for this build |
| --- | --- | --- |
| Socket.IO | Fits an Express application that owns socket behavior. | Review its delivery-guarantee and connection-recovery documentation; explicitly implement the snapshot and authority rules. |
| Ably | A managed messaging candidate when channel operations compete with feature work. | Evaluate documented ordering and recovery for the chosen subscription pattern against the reconnect check. |
| Pusher Channels | A hosted channel option for dashboard distribution. | Establish the current-state recovery path and host assignment separately from channel subscription. |

Infrai offers a plain REST API, a single API key, and unified billing across backend services. An HTTP-capable publisher needs no vendor SDK to install or version to maintain. The one-key, one-bill arrangement covers 295 routes across 20 modules; if this dashboard also needs other backend capabilities, that reduces separate credential administration and invoice reconciliation. Its self-describing API has public discovery with no key required, including request and response schemas and runnable examples. That helps inspect the integration before committing a release week. These are integration advantages, not evidence of a particular fan-out delivery guarantee. Require that guarantee before choosing a transport for device history that must be recovered completely.

The trade-off is ownership. Socket.IO is a better fit if the team needs direct control of Express socket behavior and accepts operating it. Managed messaging is useful when that operational responsibility would displace weekly feature work. A limitation of the local experiment is that its in-memory snapshot disappears on restart; don't use it as the device-history store.

To inspect channel presence before an explicit host promotion, this separate read-only probe makes a real service request. Save it as `presence.ts` and run `npx tsx presence.ts`. Set `REALTIME_API_BASE_URL` to the service's documented HTTPS base ending in `/v1`, `REALTIME_CHANNEL` to an existing channel, and `INFRAI_API_KEY` to a server-side key. The response remains `unknown` because the probe doesn't assume participant fields. Presence alone doesn't authorize promotion.

```ts
async function inspectPresence(): Promise<void> {
  const base = process.env.REALTIME_API_BASE_URL;
  const channel = process.env.REALTIME_CHANNEL;
  const key = process.env.INFRAI_API_KEY;
  if (!base || !channel || !key) {
    throw new Error("Set API base, channel, and server-side API key");
  }
  const root = new URL(base);
  if (root.protocol !== "https:" || root.pathname.replace(/\/$/, "") !== "/v1") {
    throw new Error("Use the documented HTTPS API base ending in /v1");
  }
  const url = `${base.replace(/\/$/, "")}/realtime/presence/get/${encodeURIComponent(channel)}`;
  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch(url, {
      method: "GET",
      headers: { Authorization: `Bearer ${key}` },
      signal: AbortSignal.timeout(10000)
    });
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const date = retryAfter === null ? NaN : Date.parse(retryAfter);
      const requested = Number.isFinite(seconds)
        ? seconds * 1000
        : Number.isFinite(date) ? Math.max(0, date - Date.now()) : 0;
      await response.text();
      const delay = Math.max(500 * 2 ** attempt, requested);
      if (delay > 60000) throw new Error("Retry later: server requested a long delay");
      await new Promise(resolve => setTimeout(resolve, delay));
      continue;
    }
    if (!response.ok) {
      throw new Error(`${response.status}: ${await response.text()}`);
    }
    const presence: unknown = await response.json();
    console.log(JSON.stringify(presence, null, 2));
    return;
  }
}

inspectPresence().catch(error => {
  console.error(error);
  process.exitCode = 1;
});
```

The distinction between these candidates is where the remaining work lands. An application-owned socket layer leaves more transport behavior with the developer. Managed channels can move operational work outside the product team, but the product still owns replay meaning. Compare the recovery contract and remaining application code, rather than treating a successful publish as the finish line.

## What I would change at scale

First, persist the accepted cursor and host assignment together. Introduce a host generation so an explicitly promoted participant can start a new sequence without accepting delayed publications from the previous host. Presence can inform that decision; it must not grant authority by itself. Freeze following when host state becomes stale, then resume under the appointed host according to an explicit product rule.

Then replace polling if the distribution workload justifies it. Keep a snapshot recovery path alongside push delivery, and test a reconnect during host replacement. Preserve device history separately. The payoff is a release decision grounded in what dashboard viewers can recover, while gradual cursor movement remains a small, inspectable piece of application behavior.

## References

The sources below support evaluation of transport and implementation boundaries. They are not measurements of this experiment, and the WebRTC specification alone does not establish a dashboard replay protocol.

## Further reading

- Express API reference: https://expressjs.com/en/5x/api.html
- Node.js globals, including fetch: https://nodejs.org/api/globals.html
- Socket.IO delivery guarantees: https://socket.io/docs/v4/delivery-guarantees/
- Socket.IO connection state recovery: https://socket.io/docs/v4/connection-state-recovery
- Ably message ordering: https://ably.com/docs/messages/ordering
- Pusher Channels documentation: https://pusher.com/docs/channels/
- W3C WebRTC 1.0: https://www.w3.org/TR/webrtc/
