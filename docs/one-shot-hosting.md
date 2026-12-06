# Host a one-shot for friends over the internet

A checklist for one evening: you run the server on your own computer, an AI
is the Game Master, and two to four friends join from their browsers. It
uses only what the server already has; the full references are linked at
each step.

## What you need

- A computer that stays on for the session, with **Node 22.18+, 24 or 26+**
  and git.
- **A storyteller.** Without a 16 GB graphics card, use one of:
  - an **API key** (OpenAI, OpenRouter or any OpenAI-compatible provider
    with tool calling), billed per turn; or
  - **an agent program you already pay for**, signed in on this computer
    (Claude Code, Codex, opencode, Grok Build or Pi), which narrates on its
    own plan. See [agent-harness.md](agent-harness.md), including the note
    on keeping Claude Code's account email out of its turns.

  Whichever you pick needs a context window of at least 64K tokens.
- **A way onto the internet** (step 3): a named Cloudflare Tunnel on a domain
  you have on Cloudflare, or Tailscale Funnel without one. Both are free.
- **Voice** (optional): the server's own voice chat works through a tunnel
  in its **peer-to-peer** mode (step 2). Keep Discord or another call as a
  backup: a server built from source gets no relay for voice, so a player
  behind a strict network may not connect
  ([below](#voice-relay-if-peer-to-peer-voice-is-not-enough)).

## 1. Install and build

```bash
git clone https://github.com/bgrimes-me/open-game-master.git
cd open-game-master
npm install
npm run setup        # database key, content pack, memory model, production build
```

`npm run setup` writes the database key to `.env.server`. Back that file up:
without it the database cannot be opened.

If setup prints that the content pack or the memory model did not download,
run `node scripts/import-open5e.mjs` and `npm run fetch-model` again once you
are online. The game runs without them, on the smaller built-in rules set and
with the GM recalling past scenes by exact words only.

## 2. Start the server and run the guided setup

```bash
npm run start:lan    # listens on port 3005
```

Open the setup link it prints (`http://localhost:3005/?setup=...`) on the
same computer and create your account; the first account is the admin. The
guided setup then asks, one step at a time:

1. **Storyteller.** Pick "An API key" or "An agent you already pay for" and
   press **Test backend** (or **Test the table** for an agent). Continue only
   once it says the model can run the storyteller loop.
2. **Pictures** and **Voice**: "No pictures for now" and "Text only" are fine
   for a first session. For voice chat between players, set **Admin > Server
   settings > Voice chat** to peer-to-peer, which needs no open port and
   suits a small table. The other mode needs an open UDP port, which a
   tunnel cannot carry.
3. **Players.** Paste the internet address from step 3 into **Over the
   internet** (you can also add it later), and keep
   **With an invite code**.

## 3. Put it on the internet

The table's live updates use Server-Sent Events, so pick a tunnel that
carries them. **Cloudflare's quick tunnels (`cloudflared tunnel --url`,
`*.trycloudflare.com`) do not support Server-Sent Events**
([Cloudflare's docs](https://developers.cloudflare.com/tunnel/get-started/quick-tunnels/)),
so the table would not update live through one.

- **A named Cloudflare Tunnel** (free, for a domain already on Cloudflare).
  This is the kind of tunnel the desktop apps open when they share a world.
  Install `cloudflared`, then, with your own subdomain in place of
  `game.example.com`:

  ```bash
  cloudflared tunnel login                              # pick the domain in the browser
  cloudflared tunnel create ogm                         # once
  cloudflared tunnel route dns ogm game.example.com     # once: the DNS record
  cloudflared tunnel run --url http://localhost:3005 ogm  # each session
  ```

  Your address is `https://game.example.com`.
- **Tailscale Funnel** (free, no domain): install Tailscale, sign in, then run
  `tailscale funnel 3005` and keep it running. Your address is
  `https://<computer-name>.<tailnet-name>.ts.net`. Players do not need
  Tailscale.

Put that `https://` address in the guided setup's **Players** step, or in
**Admin > Server settings > Public URL**. Invite links are built from it;
without it they would point at `localhost`.

## 4. Make account invites

With invite-only sign-up, a friend needs **two** codes the first time: an
account invite to register, and the table's room code or link to sit down.
Make account invites under **Admin > Server settings > Accounts > Invite
codes** (one code can allow several uses). Send each friend the table link together with an
account invite.

## 5. Start the one-shot

On the home screen pick **Quick start**, then **Host for friends**. It opens
the lobby of a ready-made level 1 adventure, *The Silent Bell of Marrow's
Crossing*, with four ready-made heroes. The lobby's **Room code** panel has
the link to send.

Each player opens the link, creates an account with their invite (or logs
in), picks a hero, takes the seat and presses **Ready up**. When everyone is
ready, press **Begin the adventure**. Players type in **Do** or **Say** and
press Enter; the GM answers once everyone has acted or passed.

## If something goes wrong

- **The GM does not answer:** **Admin > Guided setup > Storyteller > Test
  backend** says which step fails. `DM_DEBUG=1` in `.env.local` logs the
  model's replies and tool calls.
- **Players' screens stop updating:** check the tunnel carries Server-Sent
  Events (step 3), then reload.
- **A local model warns about a 16K window:** set `OPENAI_COMPAT_CONTEXT` to
  the window the model server really runs.

## Voice relay, if peer-to-peer voice is not enough

Peer-to-peer voice finds a path between players with public STUN servers
only. That connects most home networks; a player on mobile data or a strict
work or school network may get a call that never connects, which a TURN
relay fixes. The project's own builds get one from its broker; a server
built from source does not. Two ways to add one later:

- **No code change:** deploy [workers/tunnel-broker](../workers/tunnel-broker)
  on your own Cloudflare account with a Cloudflare Realtime TURN key
  (`TURN_KEY_ID`, `TURN_API_TOKEN`; the settings are described in its
  `wrangler.toml`), and start the server with `ODM_ICE_BROKER_URL` set to
  it. The server asks `<broker>/turn` for relay credentials
  (`src/lib/voice/mesh.ts`).
- **Your own TURN server** (such as coturn): needs a small change to
  `meshIceServers()` in `src/lib/voice/mesh.ts` so it can read the relay's
  address and credentials from the environment instead of a broker.
