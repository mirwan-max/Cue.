# Cue

Real-time in-venue connection app. It's a single-file mobile web app (`index.html`), with live sync between guests over Supabase Realtime.

## Run it

Open `index.html` in a browser, or host it anywhere static (Netlify, GitHub Pages).
It connects to the Supabase project set in `DEFAULT_SUPABASE_URL` / `DEFAULT_SUPABASE_KEY` (in `index.html`).
To point it at another project, change those values or use the **Live Sync** pill in the app header.

Without Supabase, tabs in the same browser still sync locally (BroadcastChannel).

## Test with two guests

1. Open the app on two devices, or in a normal window plus a private window, using the same room code (default `kohi-demo-1`).
2. On one of them, change **My Card** to a different guest and tap **Save Live Card**. In **Live Sync**, turn off **Show Demo Guests**.
3. Send a Cue from one device and approve it in the other device's Inbox. Both get the Greenlight, the 15-minute pass and synced pings.

## Safety: report, block, filter

- **Report:** the ⋯ button on a Discover card, ⚑ on an incoming Cue, or the link on the Greenlight Pass. Reports go to the `cue_reports` table. Guests can file reports but can't read them; review them in Supabase → Table Editor → `cue_reports` and set `status` when handled.
- **Block:** from the same sheet. The blocked guest disappears for both people (pending Cues, the Greenlight Pass and the deck). Unblock from My Card → Safety & Support.
- **Filter:** profanity, slurs and explicit terms are rejected on your own card and pings, and masked as ••• in other people's text. Phone numbers, links, emails and @handles aren't allowed on cards.
- Blocks are tied to the guest's browser session until sign-in is added.

## Database schema

Run this once in Supabase → SQL Editor:

```sql
create table if not exists public.cue_room_presence (
  id text primary key,
  room_code text not null,
  venue_id text not null,
  available boolean not null default true,
  card jsonb not null,
  updated_at timestamptz not null default now()
);

create table if not exists public.cue_signals (
  id text primary key,
  room_code text not null,
  venue_id text not null,
  from_guest_id text not null,
  to_guest_id text not null,
  signal_type text not null, -- 'cue' | 'greenlight' | 'decline' | 'ping'
  payload jsonb not null default '{}'::jsonb,
  created_at timestamptz not null default now()
);

create table if not exists public.cue_greenlights (
  id text primary key,
  room_code text not null,
  venue_id text not null,
  guest_a_id text not null,
  guest_b_id text not null,
  state jsonb not null,
  updated_at timestamptz not null default now()
);

alter table public.cue_room_presence enable row level security;
alter table public.cue_signals enable row level security;
alter table public.cue_greenlights enable row level security;

drop policy if exists "cue_presence_anon_all" on public.cue_room_presence;
create policy "cue_presence_anon_all" on public.cue_room_presence
  for all using (true) with check (true);

drop policy if exists "cue_signals_anon_all" on public.cue_signals;
create policy "cue_signals_anon_all" on public.cue_signals
  for all using (true) with check (true);

drop policy if exists "cue_greenlights_anon_all" on public.cue_greenlights;
create policy "cue_greenlights_anon_all" on public.cue_greenlights
  for all using (true) with check (true);

do $$
begin
  if not exists (
    select 1 from pg_publication_tables
    where pubname = 'supabase_realtime' and tablename = 'cue_room_presence'
  ) then
    alter publication supabase_realtime add table public.cue_room_presence;
  end if;
  if not exists (
    select 1 from pg_publication_tables
    where pubname = 'supabase_realtime' and tablename = 'cue_signals'
  ) then
    alter publication supabase_realtime add table public.cue_signals;
  end if;
  if not exists (
    select 1 from pg_publication_tables
    where pubname = 'supabase_realtime' and tablename = 'cue_greenlights'
  ) then
    alter publication supabase_realtime add table public.cue_greenlights;
  end if;
end $$;

-- Newer Supabase projects don't auto-grant table access to the public (anon) key
grant usage on schema public to anon, authenticated;
grant select, insert, update, delete on public.cue_room_presence, public.cue_signals, public.cue_greenlights to anon, authenticated;

-- Safety reports: guests can file them, but nobody can read them through the app (review in the dashboard)
create table if not exists public.cue_reports (
  id text primary key,
  room_code text not null,
  venue_id text not null,
  reporter_guest_id text not null,
  reported_guest_id text,
  reported_profile_id text not null,
  reason text not null,
  details text not null default '',
  snapshot jsonb not null default '{}'::jsonb,
  status text not null default 'open',
  created_at timestamptz not null default now()
);
alter table public.cue_reports enable row level security;
drop policy if exists "cue_reports_insert_only" on public.cue_reports;
create policy "cue_reports_insert_only" on public.cue_reports
  for insert to anon, authenticated with check (true);
grant insert on public.cue_reports to anon, authenticated;
```

> The policies are fully open so you can prototype. Tighten Row Level Security before any public launch.
> The `sb_publishable_…` key is meant to be public. Never commit an `sb_secret_…` key.
