# Riyad Gaming

Game top-ups (eFootball coins, Apple USA gift cards and more) and weekly eFootball tournaments.

- **Content** (prices, games, tournaments, leaderboard, team, news, FAQ, WhatsApp number): `data/site.json`
- **Pictures**: `images/`
- **Admin panel**: sign in at https://app.pagescms.org with GitHub and open this repository. `.pages.yml` sets up the forms.
- **Hosting**: Cloudflare Pages, deployed automatically from the `main` branch. No build command; output directory `/`.

## Esports features (all edited in the admin panel)
- **Match centre**: add rows under "Match centre". Set Status to Live, Upcoming or Finished. Rows whose Event name matches a tournament name build that cup's bracket.
- **Player of the week**: the "Player of the week" card. Leave Player name empty to hide it.
- **Player profiles**: built automatically from the leaderboard, the match centre and the tournament winners.
- **Live stream**: paste a YouTube live link in Settings → Live stream link. Empty it after the stream.
- **Facebook**: paste your page link in Settings → Facebook page link to show the page feed and buttons.
