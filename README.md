## 🤠 Howdy 

<table>
<tr>
<td width="50%" valign="top">

🚀 I'm **Astro**, a former NASA astrophysicist turned data analytics software developer who likes to click pixels in OSRS.

⌨️ I use harness engineering to build creative analytics, community events, and tools. Everything is open source: bingo template sites, bingo draft system, and Discord bots.

📬 **Want a custom event for your group?** Reach out and I'll plan it, host it, or both.

</td>
<td width="50%" valign="top">

🕹️ My goal is simple: OSRS bingo doesn't have to be a plain square board of "kill boss X times" or "get drop Y". The same tiles can power a themed board instead: a haunted house, a battleship hunt, a poker table, a board game or a race to the Moon.

🤖 I've created Discord bots to aid with event submissions since completing tiles in themed events has downstream effects on the associated website. This eases the workload of event hosting to keep updates live.

</td>
</tr>
</table>

### OSRS community events and tools

Websites and tools I designed and built for OSRS clans and their events. Click a banner to see screenshots and links:

<details>
<summary><a name="clansite"><img src="banner-clansite.png" alt="LoanSharks Clan Site: leaderboards, PvM, CAs, Shark Score and events, updated hourly" width="96%"></a></summary>

<table>
<tr>
<td colspan="2" align="center" valign="top">
  <a href="https://astroferrous.github.io/LoanSharks-Clan-Site/">
    <img src="clansite-home.png" alt="Clan site home page: this month's raids KC, EHB and XP gained, tiles for wave, boss and skilling boss KC, the latest drops and log slots, and the live Coxmas competition">
  </a>
  <br><sub><b>Home</b>: the clan's month at a glance, with the latest drops and live competitions</sub>
</td>
</tr>
<tr>
<td width="50%" align="center" valign="top">
  <a href="https://astroferrous.github.io/LoanSharks-Clan-Site/#boards/ehb/month">
    <img src="clansite-leaderboards.png" alt="Leaderboards: efficient hours bossed this month, filtered by account type, with a member search and sortable columns">
  </a>
  <br><sub><b>Leaderboards</b>: any boss, raid, skill or clue, by month, year or all time, and by account type</sub>
</td>
<td width="50%" align="center" valign="top">
  <a href="https://astroferrous.github.io/LoanSharks-Clan-Site/#members">
    <img src="clansite-player.png" alt="A member's page: hours bossed, raids, total XP, CA points, log slots, diaries and quests, an in-game style skills panel and their Shark Score">
  </a>
  <br><sub><b>Member pages</b>: skills, KC, CAs, Shark Score and recent drops for every member</sub>
</td>
</tr>
</table>

| For members | Behind the scenes |
|---|---|
| Raid, wave, boss, skilling boss and clue KC by month and year, plus CA tiers and a monthly Shark Score | A GitHub Action collects from Wise Old Man and RuneProfile every hour, at a gentle request rate |
| Every drop and log slot opens its OSRS Wiki page; every table sorts and searches | Finished months are kept, so each is only fetched once, and the last good data always stays on the page |

[Live site](https://astroferrous.github.io/LoanSharks-Clan-Site/) · [Repo](https://github.com/astroferrous/LoanSharks-Clan-Site)

</details>

<details>
<summary><a name="conquest"><img src="banner-conquest.png" alt="Gielinor Conquest: win drops, take regions, hold the map" width="96%"></a></summary>

<table>
<tr>
<td colspan="2" align="center" valign="top">
  <a href="https://astroferrous.github.io/Gielinor-Conquest/">
    <img src="conquest-map.png" alt="Gielinor Conquest war map: the OSRS world map split into ten regions and four raids, each colored by the team holding it, beside a leaderboard of regions held, the closest fights and the latest drops">
  </a>
  <br><sub><b>War map</b>: teams take regions and raids with the GP from their unique drops</sub>
</td>
</tr>
<tr>
<td width="50%" align="center" valign="top">
  <a href="https://astroferrous.github.io/Gielinor-Conquest/#asgarnia/bosses/nex">
    <img src="conquest-bosses.gif" alt="Boss log: tabs for every region and raid, Asgarnia's 16 bosses in a list, and Nex open with the animated in-game model, each drop's GE price and how many each team has">
  </a>
  <br><sub><b>Boss log</b>: 67 bosses with their in-game models, GE prices and each team's drops</sub>
</td>
<td width="50%" align="center" valign="top">
  <a href="https://astroferrous.github.io/Gielinor-Conquest/#rules">
    <img src="conquest-rules.png" alt="Gielinor Conquest rules in five short steps: kill bosses, take regions and raids, Karamja is for pets, steal from other teams, and hold the most to win">
  </a>
  <br><sub><b>Rules</b>: the whole game in five short steps</sub>
</td>
</tr>
</table>

A clickable concept with sample teams and drops.

[Live site](https://astroferrous.github.io/Gielinor-Conquest/) · [Repo](https://github.com/astroferrous/Gielinor-Conquest)

</details>

<details>
<summary><a name="tob"><img src="banner-tob.png" alt="Escape the Theatre" width="96%"></a></summary>

<table>
<tr>
<td colspan="2" align="center" valign="top">
  <a href="https://astroferrous.github.io/LoanSharks-Escape-The-Theatre/">
    <img src="tob.gif" alt="Escape the Theatre haunted mansion: clicking through the rooms shows each ToB boss and its health bar, then a tile completes, the Maiden is defeated and a level-up window pops with fireworks">
  </a>
  <br><sub><b>Haunted house</b>: four rooms, four bosses, and a level-up when a room falls</sub>
</td>
</tr>
<tr>
<td width="50%" align="center" valign="top">
  <a href="https://astroferrous.github.io/LoanSharks-Escape-The-Theatre/progress.html">
    <img src="tob-hiscores.png" alt="Escape the Theatre hiscores: each player's rank, mini board, fragments, tiles, KC and progress">
  </a>
  <br><sub><b>Hiscores</b>: every player's board, fragments and KC</sub>
</td>
<td width="50%" align="center" valign="top">
  <a href="https://astroferrous.github.io/LoanSharks-Escape-The-Theatre/progress.html">
    <img src="tob-bosses.png" alt="A player's rooms: Sotetseg defeated in the Candy Vault, and Verzik's health bar half drained in the Throne Room">
  </a>
  <br><sub><b>Boss bars</b>: tiles in quest colors, bosses drained by progress</sub>
</td>
</tr>
</table>

[Live site](https://astroferrous.github.io/LoanSharks-Escape-The-Theatre/) · [Repo](https://github.com/astroferrous/LoanSharks-Escape-The-Theatre)

</details>

<details>
<summary><a name="cards"><img src="banner-cards.png" alt="LoanSharks Card Sharks" width="96%"></a></summary>

<table>
<tr>
<td colspan="2" align="center" valign="top">
  <a href="https://astroferrous.github.io/LoanSharks-Card-Sharks/">
    <img src="card-sharks-table.gif" alt="Card Sharks Card Table: three teams' cards are dealt into poker hands as drops come in, and the chip count changes">
  </a>
  <br><sub><b>Card Table</b>: every drop becomes a card, and the hands build themselves</sub>
</td>
</tr>
<tr>
<td width="50%" align="center" valign="top">
  <a href="https://astroferrous.github.io/LoanSharks-Card-Sharks/#deck">
    <img src="card-sharks-deck.gif" alt="The Deck: a 4 by 13 board of OSRS drops as playing cards, highlighting each team's cards in turn, then showing a card's details">
  </a>
  <br><sub><b>The Deck</b>: 52 drops plus two pet jokers, and who holds each one</sub>
</td>
<td width="50%" align="center" valign="top">
  <a href="https://astroferrous.github.io/LoanSharks-Card-Sharks/#rules">
    <img src="card-sharks-rules.png" alt="Card Sharks house rules with the suits, the scoring and a royal flush on a felt table">
  </a>
  <br><sub><b>House Rules</b>: the suits, the scoring and the hand bonuses</sub>
</td>
</tr>
</table>

[Live site](https://astroferrous.github.io/LoanSharks-Card-Sharks/) · [Repo](https://github.com/astroferrous/LoanSharks-Card-Sharks)

</details>

<details>
<summary><a name="landlords"><img src="banner-landlords.png" alt="LoanSharks Landlords" width="96%"></a></summary>

<table>
<tr>
<td colspan="2" align="center" valign="top">
  <a href="https://astroferrous.github.io/LoanSharks-Landlords/">
    <img src="landlords-board.gif" alt="Landlords board: four teams roll round the board one turn at a time, claiming and upgrading spaces as net worth standings change">
  </a>
  <br><sub><b>The Board</b>: every roll moves a token, and claimed spaces show their owner and rent</sub>
</td>
</tr>
<tr>
<td width="50%" align="center" valign="top">
  <a href="https://astroferrous.github.io/LoanSharks-Landlords/#dice">
    <img src="landlords-dice.png" alt="The Dice Table: a Captain's roll of 6 and 5 lands on Chambers of Xeric and pays 8 rent to its owner, with the team's latest rolls">
  </a>
  <br><sub><b>Dice Table</b>: Captains sign in with a passphrase and roll</sub>
</td>
<td width="50%" align="center" valign="top">
  <a href="https://astroferrous.github.io/LoanSharks-Landlords/#rules">
    <img src="landlords-rules.png" alt="Landlords house rules: earning rolls, claiming spaces, upgrades and rent, Shark Cards and winning">
  </a>
  <br><sub><b>House Rules</b>: claims, rent, Shark Cards and jail</sub>
</td>
</tr>
</table>

[Live site](https://astroferrous.github.io/LoanSharks-Landlords/) · [Repo](https://github.com/astroferrous/LoanSharks-Landlords)

</details>

<details>
<summary><a name="pirate"><img src="banner-pirate.png" alt="LoanSharks Pirate Hunt" width="96%"></a></summary>

<table>
<tr>
<td colspan="2" align="center" valign="top">
  <a href="https://astroferrous.github.io/LoanSharks-Pirate-Hunt/">
    <img src="pirate-hunt-race.gif" alt="Pirate Hunt Chart Room: three fleets' pirate charts fill with hits and misses as the standings change, until one fleet sinks its whole pirate fleet">
  </a>
  <br><sub><b>Chart Room</b>: three fleets race on their own pirate charts, with live standings</sub>
</td>
</tr>
<tr>
<td width="50%" align="center" valign="top">
  <a href="https://astroferrous.github.io/LoanSharks-Pirate-Hunt/bounties.html">
    <img src="pirate-hunt-bounties.png" alt="Pirate Hunt Bounty Board: each fleet's ammo and claimed bounties, above a list of raid bounties with their ammo rewards and how many times each fleet has claimed them">
  </a>
  <br><sub><b>Bounty Board</b>: what to hunt, the ammo it pays, and what each fleet has claimed</sub>
</td>
<td width="50%" align="center" valign="top">
  <a href="https://astroferrous.github.io/LoanSharks-Pirate-Hunt/rules.html">
    <img src="pirate-hunt-rules.png" alt="Pirate Hunt rules page showing the hunt, the Admirals and the five pirate ships">
  </a>
  <br><sub><b>Hunter's Code</b>: the rules and the pirate fleet</sub>
</td>
</tr>
</table>

[Live site](https://astroferrous.github.io/LoanSharks-Pirate-Hunt/) · [Repo](https://github.com/astroferrous/LoanSharks-Pirate-Hunt)

</details>

<details>
<summary><a name="space"><img src="banner-space.png" alt="LoanSharks Space Race" width="96%"></a></summary>

<table>
<tr>
<td colspan="2" align="center" valign="top">
  <a href="https://astroferrous.github.io/LoanSharks-Space-Race/">
    <img src="space-launch.png" alt="The launch site: four teams' rockets on their pads at different stages, from a blueprint outline to fully built and fueled, with one rocket lifting off toward the Moon">
  </a>
  <br><sub><b>Launch Pad</b>: points build each rocket piece by piece, then fuel it for launch</sub>
</td>
</tr>
<tr>
<td width="50%" align="center" valign="top">
  <a href="https://astroferrous.github.io/LoanSharks-Space-Race/">
    <img src="space-control.png" alt="Mission Control cards: a launched team at 200 of 200 points and a fueling team at 159, with their rocket pieces, fuel gauges and points bars">
  </a>
  <br><sub><b>Mission Control</b>: every team's pieces, fuel and points</sub>
</td>
<td width="50%" align="center" valign="top">
  <a href="https://astroferrous.github.io/LoanSharks-Space-Race/#board">
    <img src="space-board.png" alt="The Mission Board: Moonshot tier tiles such as Raids Tile 4 worth 25 points, with a square per team showing who has done each tile">
  </a>
  <br><sub><b>Mission Board</b>: harder tiles are worth more points</sub>
</td>
</tr>
</table>

[Live site](https://astroferrous.github.io/LoanSharks-Space-Race/) · [Repo](https://github.com/astroferrous/LoanSharks-Space-Race)

</details>

<details>
<summary><a name="cox"><img src="banner-cox.png" alt="LoanSharks Coxmas Bingo" width="96%"></a></summary>

<table>
<tr>
<td width="50%" align="center" valign="top">
  <a href="https://astroferrous.github.io/LoanSharks-Christmas-Cox-2026/">
    <img src="cox-board.gif" alt="Coxmas bingo board: a snowball fight with the Great Olm's head, then tiles flipping to show their rules">
  </a>
  <br><sub><b>Bingo board</b>: click a tile to flip it to its rules</sub>
</td>
<td width="50%" align="center" valign="top">
  <a href="https://astroferrous.github.io/LoanSharks-Christmas-Cox-2026/progress.html">
    <img src="cox-leaderboard.png" alt="Coxmas clan progress leaderboard with a mini bingo card for each player">
  </a>
  <br><sub><b>Live leaderboard</b>: every player's card, synced from the sheet</sub>
</td>
</tr>
<tr>
<td width="50%" align="center" valign="top">
  <a href="https://astroferrous.github.io/LoanSharks-Christmas-Cox-2026/podium.html">
    <img src="podium.gif" alt="Coxmas bingo winners podium with spinning player models">
  </a>
  <br><sub><b>Bingo winners</b>: players' own RuneProfile models</sub>
</td>
<td width="50%" align="center" valign="top">
  <a href="https://astroferrous.github.io/LoanSharks-Christmas-Cox-2026/podium.html#kc">
    <img src="podium-kc.gif" alt="Top 5 Chambers of Xeric KC podium with spinning player models">
  </a>
  <br><sub><b>Top 5 event KC</b>: standings from Wise Old Man</sub>
</td>
</tr>
</table>

[Live site](https://astroferrous.github.io/LoanSharks-Christmas-Cox-2026/) · [Repo](https://github.com/astroferrous/LoanSharks-Christmas-Cox-2026)

</details>

<details>
<summary><a name="draft"><img src="banner-draft.png" alt="LoanSharks Team Draft" width="96%"></a></summary>

<table>
<tr>
<td colspan="2" align="center" valign="top">
  <a href="https://astroferrous.github.io/OSRS-Team-Draft/">
    <img src="draft-board.gif" alt="Team Draft board: a snake draft fills four teams pick by pick, with each player's CA tier, EHB, combat level, raid KC, Slayer and clues, and team totals including GMs">
  </a>
  <br><sub><b>Live draft</b>: everyone watches the picks land, with each team's EHB, combat, raid, Slayer and clue totals</sub>
</td>
</tr>
<tr>
<td width="50%" align="center" valign="top">
  <a href="https://astroferrous.github.io/OSRS-Team-Draft/">
    <img src="draft-editor.png" alt="The admin's view: Undo, pick order, Teams, Update stats, Reset and a sound button, a selected player with a Draft button, the pool sorted by EHB, and a Move menu on every drafted player">
  </a>
  <br><sub><b>Admin controls</b>: select a player, then Draft; captains draft for their own team on their turn</sub>
</td>
<td width="50%" align="center" valign="top">
  <a href="https://astroferrous.github.io/OSRS-Team-Draft/">
    <img src="draft-teams.png" alt="Team setup: the number of teams, and a color, name and captain for each">
  </a>
  <br><sub><b>Team setup</b>: 2 to 12 teams, each with a color and a captain</sub>
</td>
</tr>
</table>

| For viewers | For the host |
|---|---|
| See who's on the clock, the teams up next, the player pool and every team, live | The player pool comes from a Google Sheet, and every pick is saved back to it |
| Every player's CA tier, EHB, Slayer level and CoX, CM, ToB, HMT, ToA and TFA KC | Stats come from Wise Old Man for everyone on the sheet, in the clan chat or not |
| New picks flash in the team's color | Choose snake, round robin or free pick, and undo any change, even a reset |

[Live site](https://astroferrous.github.io/OSRS-Team-Draft/) · [Repo](https://github.com/astroferrous/OSRS-Team-Draft)

</details>

<details>
<summary><a name="character"><img src="banner-character.png" alt="OSRS Character Builder: any look, any item, real in-game models" width="96%"></a></summary>

<table>
<tr>
<td colspan="2" align="center" valign="top">
  <a href="https://astroferrous.github.io/OSRS-Character-Builder/">
    <img src="character-builder.png" alt="Character builder: a 3D character in Torva armor, with the look and color options on the left, worn gear and item search on the right, and emotes and picture options below">
  </a>
  <br><sub><b>Builder</b>: pick a look, search for gear and turn the character around in 3D</sub>
</td>
</tr>
<tr>
<td width="50%" align="center" valign="top">
  <a href="https://astroferrous.github.io/OSRS-Character-Builder/">
    <img src="character-look.png" alt="Look options: body type, hair, facial hair, top, sleeves, wrists, bottoms and shoes, with the in-game colors, beside a character with a high ponytail">
  </a>
  <br><sub><b>Look and pose</b>: the game's own styles and colors, with 43 emotes</sub>
</td>
<td width="50%" align="center" valign="top">
  <a href="https://astroferrous.github.io/OSRS-Character-Builder/">
    <img src="character-pictures.png" alt="Six profile pictures made with the builder, each a different character on a different background color">
  </a>
  <br><sub><b>Pictures</b>: head and shoulders or full body, on any background color or none</sub>
</td>
</tr>
</table>

| For players | Behind the scenes |
|---|---|
| Wear any of 5,568 items, found by name or slot | A Python tool reads the models, icons, colors and animations from the game's own files |
| Stand, walk, run or emote, and pause on the exact frame you want | The game's rules apply: helmets hide hair, and two-handed weapons clear the shield |
| Download a picture up to 2048 pixels wide, or share the character as a link | One command rebuilds the data after a game update |

[Live site](https://astroferrous.github.io/OSRS-Character-Builder/) · [Repo](https://github.com/astroferrous/OSRS-Character-Builder)

</details>

<details>
<summary><a name="soulbane"><img src="banner-soulbane.png" alt="SoulBane PB Leaderboard: raid, wave and boss leaderboards, with the four raid mega-rares over a graveyard" width="96%"></a></summary>

<table>
<tr>
<td colspan="2" align="center" valign="top">
  <a href="https://astroferrous.github.io/SoulBane-Personal-Bests/">
    <img src="soulbane-hall.png" alt="Hall of Fame: a moonlit pixel-art graveyard with drifting souls behind a podium of three players, with gold, silver and bronze cups and how many leaderboards each player is on">
  </a>
  <br><sub><b>Hall of Fame</b>: a podium of the players on the most leaderboards</sub>
</td>
</tr>
<tr>
<td colspan="2" align="center" valign="top">
  <a href="https://astroferrous.github.io/SoulBane-Personal-Bests/#raids">
    <img src="soulbane-raids.png" alt="Raid records: four torch-lit alcoves, one per raid, holding the twisted bow, Scythe of Vitur, Tumeken's shadow and Obligator, each above a gold plaque with the clan's fastest time and the team that set it">
  </a>
  <br><sub><b>Raids</b>: the clan's fastest times, then rankings by raid, mode and team size, with teammates grouped together</sub>
</td>
</tr>
<tr>
<td width="50%" align="center" valign="top">
  <a href="https://astroferrous.github.io/SoulBane-Personal-Bests/#waves">
    <img src="soulbane-waves.png" alt="Waves page: Dizana's quiver and the infernal cape on plinths above the ranked Fortis Colosseum and Inferno times">
  </a>
  <br><sub><b>Waves</b>: the Colosseum, the Inferno and the Fight Cave</sub>
</td>
<td width="50%" align="center" valign="top">
  <a href="https://astroferrous.github.io/SoulBane-Personal-Bests/#bosses">
    <img src="soulbane-bosses.png" alt="Bosses page, laid out like the in-game Collection Log: all 22 bosses in a list with their clan records, and Zulrah open beside it with its in-game model, the record holder and seven ranked times">
  </a>
  <br><sub><b>Bosses</b>: an in-game style log of 22 bosses with their animated models, Awakened modes and Doom's deepest delve</sub>
</td>
</tr>
</table>

| For players | For mods |
|---|---|
| Type `/pb raid`, `/pb waves` or `/pb boss`, pick which one, and add the time and screenshot | Each PB lands in a private review channel with the player's current PB and the clan record |
| The bot pings you with the result, and the reason if it was rejected | **Approve** puts the time on the website; **Reject** asks for a reason |

[Live site](https://astroferrous.github.io/SoulBane-Personal-Bests/) · [Repo](https://github.com/astroferrous/SoulBane-Personal-Bests)

</details>

---

### 🤖 LoanSharks Submissions bot

A Discord bot that takes the busywork out of team events like Pirate Hunt and Landlords by automatically updating event leaderboards and downstream effects when contestants submit proof for a tile.

<table>
<tr>
<td width="50%" align="center" valign="top">
  <img src="bot-receipt.png" alt="The bot's receipt in Discord: a player submitted Raids Tile 4 for their team, with the screenshot, waiting for a host to check it">
  <br><sub><b>Receipt</b>: the player's submission, waiting for a host</sub>
</td>
<td width="50%" align="center" valign="top">
  <img src="bot-review.png" alt="The host review card: the screenshot with the bounty, team, player, reward, team claims so far, and Approve and Reject buttons">
  <br><sub><b>Review card</b>: hosts approve or reject in one click</sub>
</td>
</tr>
</table>

| For players | For hosts |
|---|---|
| Type `/submit`, pick the bounty from a searchable list, attach the screenshot and send | Each submission lands in a private review channel with the screenshot, team, reward and claims so far |
| A receipt in the channel turns to ✅ or ❌, with the reason, once a host has checked it | **Approve** adds the claim to the event sheet, so the website updates by itself; **Reject** asks for a reason |

[Repo](https://github.com/astroferrous/LoanSharks-Discord-Bot)

---

### 🔌 Official RuneLite plugins

| Plugin | What it does |
|---|---|
| [**Happy Jewelry**](https://github.com/astroferrous/happy-jewelry) | Plays a sound when your jewelry gets tickled |
| [**Personalized Friend Sounds**](https://github.com/astroferrous/personalized-friend-sounds) | Set a custom sound and overhead text for each friend when they show up near you |

---

<sub>Built with HTML, CSS and JavaScript · three.js · Google Sheets · Discord · Cloudflare Workers · Wise Old Man and RuneProfile APIs · GitHub Pages</sub>
