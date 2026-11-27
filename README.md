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

## Accounts & access

- **Sign-in:** one tap ("Enter Cue") creates a private Supabase account on that device (anonymous sign-in, which must be enabled under Authentication → Sign In / Providers). No email or password yet.
- **18+:** the welcome screen asks for a birthday. The `cue_profiles` table rejects anyone under 18, and a card's age must match the birthday or the database refuses it.
- **Locked down:** the public key can't read or write any Cue data. Signed-in guests only see guests in their current room, and only change their own card. They only read Cues sent to or from them.
- **Bans:** set `banned = true` on a row in `cue_profiles`. That person can't post a card or send Cues any more.
- **Delete my account:** My Card → Safety & Support. It removes the person's card, Cues, blocks, profile and login.

## Safety: report, block, filter

- **Report:** the ⋯ button on a Discover card, ⚑ on an incoming Cue, or the link on the Greenlight Pass. Reports go to the `cue_reports` table. Guests can file reports but can't read them; review them in Supabase → Table Editor → `cue_reports` and set `status` when handled.
- **Block:** from the same sheet. The blocked guest disappears for both people (pending Cues, the Greenlight Pass and the deck). Unblock from My Card → Safety & Support.
- **Filter:** profanity, slurs and explicit terms are rejected on your own card and pings, and masked as ••• in other people's text. Phone numbers, links, emails and @handles aren't allowed on cards.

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

-- ═══ Cue v2: accounts, 18+, persistent blocks, bans, locked-down access ═══

create table if not exists public.cue_profiles (
  id uuid primary key references auth.users(id) on delete cascade,
  birthdate date not null,
  banned boolean not null default false,
  agreed_at timestamptz not null default now(),
  created_at timestamptz not null default now(),
  constraint cue_profiles_adult check (birthdate <= (current_date - interval '18 years')),
  constraint cue_profiles_plausible check (birthdate >= date '1920-01-01')
);

create table if not exists public.cue_blocks (
  blocker uuid not null references auth.users(id) on delete cascade,
  blocked text not null,
  blocked_name text not null default '',
  created_at timestamptz not null default now(),
  primary key (blocker, blocked)
);

alter table public.cue_profiles enable row level security;
alter table public.cue_blocks enable row level security;

-- Helpers (security definer so policies can look things up without recursion)
create or replace function public.cue_my_room() returns text
language sql stable security definer set search_path = public as $$
  select room_code from public.cue_room_presence where id = auth.uid()::text
$$;

create or replace function public.cue_my_age() returns int
language sql stable security definer set search_path = public as $$
  select date_part('year', age(current_date, birthdate))::int from public.cue_profiles where id = auth.uid()
$$;

create or replace function public.cue_can_act() returns boolean
language sql stable security definer set search_path = public as $$
  select exists (select 1 from public.cue_profiles where id = auth.uid() and not banned)
$$;

create or replace function public.cue_blocked_between(other text) returns boolean
language sql stable security definer set search_path = public as $$
  select exists (
    select 1 from public.cue_blocks
    where (blocker = auth.uid() and blocked = other)
       or (blocker::text = other and blocked = auth.uid()::text)
  )
$$;

-- Nobody uses the public (anon) key for data any more
revoke all on public.cue_room_presence, public.cue_signals, public.cue_greenlights, public.cue_reports,
  public.cue_profiles, public.cue_blocks from anon;
grant select, insert, update, delete on public.cue_room_presence to authenticated;
grant select, insert on public.cue_signals to authenticated;
grant select, insert, update on public.cue_greenlights to authenticated;
grant insert on public.cue_reports to authenticated;
grant select, insert on public.cue_profiles to authenticated;
grant select, insert, update, delete on public.cue_blocks to authenticated;

-- Remove the old wide-open prototype policies
drop policy if exists "cue_presence_anon_all" on public.cue_room_presence;
drop policy if exists "cue_signals_anon_all" on public.cue_signals;
drop policy if exists "cue_greenlights_anon_all" on public.cue_greenlights;
drop policy if exists "cue_reports_insert_only" on public.cue_reports;

-- Profiles: your own row only. Age is checked by the table itself; bans are set by you in the dashboard.
drop policy if exists "cue_profiles_own_select" on public.cue_profiles;
create policy "cue_profiles_own_select" on public.cue_profiles for select to authenticated
  using (id = auth.uid());
drop policy if exists "cue_profiles_own_insert" on public.cue_profiles;
create policy "cue_profiles_own_insert" on public.cue_profiles for insert to authenticated
  with check (id = auth.uid() and banned = false);

-- Presence: see your own row, plus guests in your current room who haven't blocked (or been blocked by) you
drop policy if exists "cue_presence_select" on public.cue_room_presence;
create policy "cue_presence_select" on public.cue_room_presence for select to authenticated
  using (id = auth.uid()::text or (room_code = public.cue_my_room() and not public.cue_blocked_between(id)));
drop policy if exists "cue_presence_insert" on public.cue_room_presence;
create policy "cue_presence_insert" on public.cue_room_presence for insert to authenticated
  with check (id = auth.uid()::text and public.cue_can_act() and (card->>'age')::int = public.cue_my_age());
drop policy if exists "cue_presence_update" on public.cue_room_presence;
create policy "cue_presence_update" on public.cue_room_presence for update to authenticated
  using (id = auth.uid()::text)
  with check (id = auth.uid()::text and public.cue_can_act() and (card->>'age')::int = public.cue_my_age());
drop policy if exists "cue_presence_delete" on public.cue_room_presence;
create policy "cue_presence_delete" on public.cue_room_presence for delete to authenticated
  using (id = auth.uid()::text);

-- Signals: only ones you sent or received; you can't message someone who blocked you
drop policy if exists "cue_signals_select" on public.cue_signals;
create policy "cue_signals_select" on public.cue_signals for select to authenticated
  using (to_guest_id = auth.uid()::text or from_guest_id = auth.uid()::text);
drop policy if exists "cue_signals_insert" on public.cue_signals;
create policy "cue_signals_insert" on public.cue_signals for insert to authenticated
  with check (
    from_guest_id = auth.uid()::text
    and public.cue_can_act()
    and (signal_type in ('block', 'unblock') or not public.cue_blocked_between(to_guest_id))
  );

-- Greenlights: only the two people in it
drop policy if exists "cue_greenlights_members" on public.cue_greenlights;
create policy "cue_greenlights_members" on public.cue_greenlights for select to authenticated
  using (auth.uid()::text in (guest_a_id, guest_b_id));
drop policy if exists "cue_greenlights_insert" on public.cue_greenlights;
create policy "cue_greenlights_insert" on public.cue_greenlights for insert to authenticated
  with check (auth.uid()::text in (guest_a_id, guest_b_id) and public.cue_can_act());
drop policy if exists "cue_greenlights_update" on public.cue_greenlights;
create policy "cue_greenlights_update" on public.cue_greenlights for update to authenticated
  using (auth.uid()::text in (guest_a_id, guest_b_id))
  with check (auth.uid()::text in (guest_a_id, guest_b_id));

-- Reports: file as yourself; nobody can read them through the app
drop policy if exists "cue_reports_insert_own" on public.cue_reports;
create policy "cue_reports_insert_own" on public.cue_reports for insert to authenticated
  with check (reporter_guest_id = auth.uid()::text);

-- Blocks: your own list only
drop policy if exists "cue_blocks_own" on public.cue_blocks;
create policy "cue_blocks_own" on public.cue_blocks for all to authenticated
  using (blocker = auth.uid()) with check (blocker = auth.uid());

-- Delete my account: removes the person's data and their login
create or replace function public.delete_my_account() returns void
language plpgsql security definer set search_path = public as $$
declare uid uuid := auth.uid();
begin
  if uid is null then raise exception 'not signed in'; end if;
  delete from public.cue_room_presence where id = uid::text;
  delete from public.cue_signals where from_guest_id = uid::text or to_guest_id = uid::text;
  delete from public.cue_greenlights where guest_a_id = uid::text or guest_b_id = uid::text;
  delete from public.cue_blocks where blocker = uid;
  delete from public.cue_profiles where id = uid;
  delete from auth.users where id = uid;
end
$$;
revoke all on function public.delete_my_account() from public, anon;
grant execute on function public.delete_my_account() to authenticated;
```

> The policies are fully open so you can prototype. Tighten Row Level Security before any public launch.
> The `sb_publishable_…` key is meant to be public. Never commit an `sb_secret_…` key.
