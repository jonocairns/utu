# Utu

*Utu* is te reo Māori for reciprocity: restoring balance after a wrong. Here, it's a guild-run kill-on-sight list and bounty game for open-world PvP on WoW: Forever.

- **Mark gankers.** Bounties grow with marks and ganks, and cool off when the ganking stops.
- **Get warned** when a marked player is nearby, and call guildies for help.
- **Claim kills** for points, and climb the seasonal hunter leaderboard.

Open it with `/utu`, the minimap button, or the addons dropdown by the minimap. Settings are in the window.

## Watchlist

Use **Watchlist** for same-faction players you want a heads-up about. Type a character name or target them and click **Add to Watchlist**. You can also right-click a player and choose **Add to Watchlist**, or use `/utu watch Name`. Pick an editable reason such as **Ninja looting** or write what happened. `/utu add` routes your current target by faction and offers presets for Wanted marks too.

Reports sync with guildies running 0.11.0 or later. Select someone in the Watchlist to see the reports and edit or remove yours. Reports expire on the same schedule as Wanted marks. Utu warns you in chat when a watched player whispers you, invites you, or appears in your party or raid. The warning uses the latest active reason from a guildie you haven't muted. Watchlist reports carry no bounty.

## Recent players

Open **Recent** or type `/utu recent` to find named players Utu saw through nameplates, mouseover, targeting, or your group roster. Search by name or place, filter by faction, or select **Targets & group**. Each row opens the appropriate reason picker, even when the player has left.

The history stays on your client for this session. It keeps up to 60 players per faction from the last 20 minutes, with 20 slots per faction reserved for targets and group members.

## Install with WowUp

WowUp keeps Utu up to date for you.

1. Install [WowUp](https://wowup.io) (the CurseForge edition, WowUp-CF) and open it.
2. Pick **World of Warcraft: Forever** in the game dropdown at the top. If it isn't listed, add it under **Options → World of Warcraft** by choosing `World of Warcraft\_forever_\Wow.exe`.
3. Go to **Get Addons**, click **Install from URL**, paste `https://github.com/jonocairns/utu`, then **Import** and **Install**.
4. In **My Addons**, right-click **Utu** and tick **Auto Update**. WowUp leaves this off for Forever addons by default.
5. Restart the game, or `/reload` if it was already running.

After that, new versions install themselves while WowUp is running, or click **Update** in My Addons. If you'd installed Utu by hand before, delete `Interface/AddOns/Utu` before step 3, so WowUp manages it.

**By hand instead:** unzip the latest [release](https://github.com/jonocairns/utu/releases/latest) into `World of Warcraft/_forever_/Interface/AddOns/`, so you have `AddOns/Utu/Utu.toc`.

**Turn on enemy nameplates (V).** They're the main way Utu spots players.

## How it works

| | |
|---|---|
| **Bounty** | Each guildie's mark adds 100, and each guildie they kill (a gank) adds 100. Repeat ganks on the same person in a week count less each time. The bounty halves every 14 days, and drops 50 per claimed kill. |
| **Level** | Lv 1 and up: Suspect 1+, Marked 4+, Wanted 8+, Most Wanted 14+, Notorious 20+, Public Enemy 28+, Legendary 40+. Marks expire after about 8 weeks unless refreshed. |
| **Kill value** | **5 + 3 × level** for the killing blow, ignoring your own marks and deaths (no farming alts). Worth nothing if they're 10+ levels below you. **+50% each** for Top Bounty, revenge (they killed a guildie in the last hour) or rescue (answering a help call), and first blood (your first kill of them this season). Grouped guildies who hit them in the last 20 seconds get half. |
| **On Forever** | Addons get no combat log, so kills come from honour gains, and grey kills don't score. After you die, the prompt offers to mark attackers from the death recap. Open **Review** to change individual choices or add an optional guild encounter note. Nearby suggestions can be marked individually. |
| **Grudges** | Just for you. Utu remembers who killed you: the warning says how often, and someone who killed you 3+ times in a row, minutes apart, shows as **camped you**. For a player who went over the line, check **Hate** under **Review** on the death prompt and apply your choices, right-click them, or type `/utu hate Name`. Hated players get a red warning and a screen flash, warn again when they come back, and stay flagged after they drop off the list. `/utu grudges` lists them all. Bounties and points don't change. |
| **Help calls** | Sent when a marked player, or anyone 5+ levels above you, attacks you. Or call by hand with `/utu sos` or a key binding. Guildies nearby (400 yd by default) get a banner with the direction and an **On my way** button. Killing the attacker within 3 minutes pays +50%. |
| **World map** | Help calls (blue square, for 3 minutes) and KoS sightings (skull, for 5 minutes) show where the guildie was. They show on the continent map too, fade as they age, and go when the player is killed. Hover for who and when. Turn them off with `/utu set mapPins off`. |
| **Seasons** | Every 8 weeks the leaderboard resets. Hunter ranks run from Tracker I to Grim Reaper, then Legend N, and there are badges along the way. |
| **Enemy guilds** | A guild's bounty is the sum of its members'. The whole guild becomes kill on sight at guild Lv 30 with 10+ ganks on us. |
| **Battlegrounds** | Don't count. |

## Staying out of your way

- Each marked player alerts you once per zone visit, and not at all if you marked them while targeting them. Several at once become one banner.
- Players under bounty Lv 3 don't alert, unless you marked them. Battlegrounds and arenas are quiet.
- Guild events go to the **Activity** tab. Chat only shows what's about you, near you, or big news.
- **Mute a guildie** whose marks you don't care about: right-click their name, use **Mute...** under a player's marks, or the **Muted** button in Activity. It's just for you: bounties and points don't change.
- Entering a zone where guildies were recently ganked shows one threat toast.

## Officers

The **Officer** tab sets guild-wide rules: who can mark and pardon, the guild kill-on-sight level, bounty half-life and season length. They're saved in the guild info, so everyone gets the same rules. It also reviews suspicious claims (`farm?`, `inflated?`) and can strike them for everyone.

## Help

- **What changed?** The first login after an update lists it in chat, and `/utu news` shows it again. Every version is in the [changelog](../CHANGELOG.md).
- **Marks not syncing?** Both of you need to be online. `/utu sync` shows what was sent and who you've heard from.
- **Names with spaces:** use quotes in commands: `/utu add "Kind Eyes" camps the flight path`.
- **Shows as out of date?** Make sure you're on the latest version. Forever 1.60.1 is interface `16001`.
- **Faked marks or claims:** there's no server, so a guildie who scripts addon messages could pass off marks, removals or claims in your name. Your client checks anything synced in your name against what you actually did, warns you if it doesn't match ("Possible forgery"), and lists it in `/utu sync`. Your own marks and claims carry a signature only your computer can make, so ones lost in a game crash aren't mistaken for fakes. Ones made on another computer still are. Re-add a removed mark with `/utu add`; tell an officer about claims.
- **Commands:** `/utu help`. Claims are self-reported, and officer review is the check.
