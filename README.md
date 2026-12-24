Steam Cost-Per-Play & Backlog Optimizer
​A lightweight, mobile-first web app that analyzes your Steam purchase history and library playtime to calculate your true cost-per-hour ($/hr), track spending across eras, and rank your highest-value unplayed backlog games.
​100% Client-Side & Private: All file parsing, fuzzy matching, and calculations happen locally in your browser. Your Steam data is never uploaded to any server.
​Live Demo
​Once published via GitHub Pages, access the app at:
https://<your-username>.github.io/<your-repo-name>/
​Features
​True Cost-Per-Play Accounting: Automatically excludes Steam Wallet top-ups and refunded transactions so spend isn't double-counted.
​Hardware Separation: Detects hardware purchases (e.g., Steam Deck, Valve Index) and lets you toggle them on/off.
​Interactive SVG Charts: Cumulative $/hr timeline with $0.50/hr and $1.00/hr benchmarks, plus annual spend vs. matched hours.
​Backlog Rank & +15h Simulator: Scores underplayed games (< 5h) by genre taste fit and sunk cost, with a live simulator to see how playing 15 hours of a backlog title lowers your overall $/hr.
​Offline Steam Deck Flagging: Highlights games with high achievement completion but low logged hours.
​1-Click Snapshot Export: Save a standalone, personalized .html snapshot with your data embedded for offline viewing or sharing.
​How to Export Your Steam Data
​1. Playtime & Library CSV
​Visit lorenzostanco.com/lab/steam/, enter your public Steam profile, and export your library as a CSV.
​2. Purchase History
​Go to store.steampowered.com/account/history/, click Load More Transactions until all history is visible, then copy and paste the table directly into the app's text box (or save it as a .txt / .csv file).
​3. Optional Lifetime Spend Verification
​Check your total external spend at help.steampowered.com/en/accountdata/AccountSpend and enter it in the optional verification field to see any reconciliation difference.
​Hosting on GitHub Pages
​1. Upload index.html and README.md to the root of a public GitHub repository.
​2. Open Settings → Pages.
​3. Under Build and deployment, set Source to Deploy from a branch, choose main and / (root), and click Save.
​4. Wait ~1 minute for GitHub Pages to publish your live link.
​Privacy
​This project has zero backend, zero analytics, and zero external CDN dependencies. All CSV/text processing runs exclusively inside your browser's memory and disappears when you close the tab (unless you choose to download a local snapshot).# steam_cost_per_play
cost dashboard for steam
