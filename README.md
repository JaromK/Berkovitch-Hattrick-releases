# Berkovitch Hattrick add-on (Firefox, Chrome, Edge)

**Firefox:** open [berkovitch-hattrick-1.51.0.xpi](https://github.com/JaromK/Berkovitch-Hattrick-releases/raw/main/xpi/berkovitch-hattrick-1.51.0.xpi) (version 1.51.0) in Firefox:
click the link, then open the downloaded file, or drag it into a Firefox window. Firefox asks
whether to add it. Updates install automatically (Firefox checks about once a day; to check now:
about:addons → gear → Check for Updates).

**Chrome or Edge** (installed by hand, no store):
1. Download [berkovitch-hattrick-chrome.zip](https://github.com/JaromK/Berkovitch-Hattrick-releases/raw/main/chrome/berkovitch-hattrick-chrome.zip) (version 1.51.0) and unzip it
   into a folder you keep (e.g. a folder "Berkovitch Hattrick" in Documents).
2. Open `chrome://extensions` (Edge: `edge://extensions`), turn on **Developer mode**, click
   **Load unpacked** and pick that folder.
3. Updates: when a new version is out, Hattrick pages show a notice. Download the zip again, unzip it
   over the same folder, then click the reload button on the add-on in `chrome://extensions`.

In Chrome and Edge the add-on's background work (reading match reports, simulating) runs in a small
minimized window that closes by itself.

## What it does

The add-on adds information to Hattrick pages you already use. Everything it adds is marked with a small
box or badge; Hattrick's own pages work as before. Hover most numbers for an explanation.

### Transfer market and player pages

- **Wage badge** (coloured %) next to a player's wage: where his wage sits in the range the
  [WageWizard](https://www.lizardopoli.altervista.org/wagewizard/) formula expects for his skills and age.
  0% = the bottom of the range (red), 100% = the top (green). Shown on transfer search results, on your
  Players page and on player pages.
- **Average price badge** (blue, `⌀ price (count)`) on transfer search results: the average price of
  similar players with the same specialty, from Hattrick's Transfer Compare.

### Your Players page

- **Training:** weeks until each player's next level-up in the skill you train (Hattrick's own estimate).
- **Stamina:** next to Hattrick's stamina bar, his stamina inside that level, e.g. `7.4 today` = solid, a bit
  above the middle (hover for details).
  - **How it gets there: open the match orders page of your next match.** That's where the add-on reads it
    (and keeps it); looking at finished matches doesn't add it. Do this after each game you play, e.g.
    set Tuesday's orders after Saturday's game and Saturday's after Tuesday's.
  - `today` (players in that lineup): includes this week's training — it comes from Hattrick's own forecast
    for the match. Other players show the value from their latest match, e.g. `8.1`, if they played it
    through. Players with neither show nothing yet.

- **Download with the add-on values:** in Hattrick's players table ("Show table"), next to **Download as
  CSV**, a second link downloads the same table plus the wage %, the next level-up and the stamina. It opens
  in Excel.

### Match orders (before a match)

- **Review tab – Simulations:** one box with three free match simulators —
  [HT Prediction Lab](https://htpredictionlab.com/), [DHTH](https://www.dhth.net/) and
  [xflygame](https://xflygame.com/httool/en/match-odds-calculator.html) — using your predicted ratings
  against the opponent's ratings in the match you pick under "Opponent's previous matches". Press
  **Simulate** (or **Simulate all**) — a simulator you switch on keeps running after lineup changes until
  you leave the match orders page; **Open ↗** opens that site with everything filled in. HatStats,
  LoddarStats and a ratings table are at the top; details are under "Notes".
- **End of the page – Ratings late in the match & substitutions** (open the Review tab once first):
  - your ratings at kick-off and at 60'–85', as players get tired;
  - each player's energy at 55'–85' (red = very tired);
  - **Best substitutions:** the bench players worth bringing on, at which minute, how much each helps
    the expected result ("clear gain" = about one goal more every ten matches) and how your ratings
    change from then on. Your team orders are taken into account; after you change them, press
    **Send Orders** and the box updates.

### Played matches

- **Simulations with the actual ratings:** the same three simulators with the ratings both teams really
  had — a free stand-in for Hattrick's paid Match Replay. Press **Simulate** or **Simulate all**.
- **Stars every 10 minutes** (your own team's matches): both teams' total stars at 10', 20' … 90' and the
  difference. Takes 10–20 seconds to appear.

### Staff page

- **Team spirit predictor:** your team spirit before and after each league and national cup game this
  season and for the coming ones. Pick PIC / Normal / MOTS for each coming game to see its effect,
  including your predicted midfield where the orders are set. Transfer drops are picked up from your
  messages.

### Training page

Open it once in a while: the add-on remembers your stamina training share and training day for the
stamina estimates.

### Youth academy

- **Scout log:** every scout report you get is kept; **Export scout log (CSV)** downloads them all.
- Opening [Scoutrick](https://www.scoutrick.org/players)'s "Your players" page adds each youth player's
  Scoutrick score to the log.

### Finances

On the Seasonal and Youth Finance Reports, **All seasons total** adds up every season you have played.

## Good to know

- **Your data stays in your browser.** What the add-on remembers (stamina, scout log, finance seasons, team
  spirit settings) is kept in this browser profile only. Firefox and Chrome / Edge each keep their own, and
  removing the add-on erases it — after installing in a new browser, open your next match orders page (for
  the stamina) and press **Read the match reports** on the Staff page (for the team spirit predictor).
- **Hidden tabs:** to read a match report, simulate a match or read Hattrick's forecasts, the add-on opens
  pages in a background tab for a few seconds and closes them again (hidden in Firefox; in Chrome and Edge
  inside a small minimized window).
- **Other sites:** match ratings are sent to HT Prediction Lab, DHTH or xflygame only when you press
  Simulate (or open them).

## Credits

WageWizard (wage formula); HT Prediction Lab, DHTH and xflygame (simulators); Foxtrick (HatStats,
LoddarStats, player contribution table); the Team Spirit Predictor engine (ts-predictor.vercel.app);
the HattrickWiki "Stamina and age" table (study by Schum); Hattrick Youthclub (scout comment phrases);
the Chrome / Edge copy includes Mozilla's [webextension-polyfill](https://github.com/mozilla/webextension-polyfill)
(MPL 2.0).

Energy and player strength formulas from [Stamin.IA!](https://lizardopoli.altervista.org/staminia/) by
Geremia Taglialatela ([source](https://github.com/tagliala/StaminIA)), used under its BSD licence:

> Copyright (c) 2012, GEREMIA TAGLIALATELA. All rights reserved.
>
> Redistribution and use in source and binary forms, with or without modification, are permitted provided that
> the following conditions are met: 1. Redistributions of source code must retain the above copyright notice,
> this list of conditions and the following disclaimer. 2. Redistributions in binary form must reproduce the
> above copyright notice, this list of conditions and the following disclaimer in the documentation and/or
> other materials provided with the distribution.
>
> THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED
> WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A
> PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY
> DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO,
> PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION)
> HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING
> NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE
> POSSIBILITY OF SUCH DAMAGE.
