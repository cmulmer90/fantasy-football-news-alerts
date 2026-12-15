# Fantasy News Alerts

A personal project that watches NFL player news and alerts me when it may affect my fantasy football teams.

**Status:** early planning. Nothing is deployed yet.

## The problem

When news breaks about an NFL player, there is often a short window to pick up the player who benefits. Doing that well means noticing the news, working out who is affected, and checking who is available in the league, all within minutes.

## How it will work

1. **Listen** for public news about a small list of NFL players.
2. **Assess** how the news may change projections for that player and related players, such as the next one on the depth chart.
3. **Check** my league: scoring settings, my roster, and which players are available.
4. **Alert** me with a suggested move and the reasoning behind it.

I review every suggestion and make any roster moves myself. The app does not make transactions.

## Yahoo Fantasy data

The project is designed to use read-only access to the Yahoo Fantasy Sports API, subject to Yahoo's approval.

| Data | Why it is needed |
|---|---|
| League settings and scoring | Value players under my league's rules |
| Team rosters | See who I have and who could be dropped |
| Player availability | Tell free agents apart from players on waivers |
| Matchups | Account for the current week's and future needs |
| Transactions | Keep roster information up to date |

## Scope and privacy

- For one user (me) and one private league that I play in
- Non-commercial, and not distributed in any app store
- Yahoo data is not sold or shared with other users
- League data may be processed by an AI model to generate my suggestions
- Sign-in will use Yahoo's OAuth flow, so the app never sees my Yahoo password
- Credentials and league data are kept out of this repository

## Disclaimer

This is an independent project. It is not affiliated with or endorsed by Yahoo or the NFL.
