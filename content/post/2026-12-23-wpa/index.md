---
title: "WPA: how much players change their team’s chance to win"
author: kearneymw
date: 2026-12-23
categories:
  - sports
tags:
  - hoop2vec
  - hike2vec
  - NBA
  - NFL
cover: win-probability.png
coverAlt: "Line chart of the Knicks' chance to win Game 4 of the 2026 NBA Finals. It sinks to the low single digits, then jumps from 9 to 92 percent on OG Anunoby's tip-in."
build:
  publishResources: false
---

The Knicks were down by one with about four seconds left in Game 4 of last June's NBA Finals. Jalen Brunson's long three bounced off the front of the rim. OG Anunoby reached up with his right hand and tipped it in, and the Knicks beat the Spurs 107 to 106.

The box score gave Anunoby two points and a rebound. I have a model that gives each team's chance to win after every play, based on the score, the clock, and who has the ball. Just before the tip, it had the Knicks at 9 percent. Just after, it had them at 92 percent. That's a gain of 83 percentage points.

That chance to win is called win probability, and almost every play changes it. Win probability added, or WPA, works out how much of each change belongs to each player. Then it adds those pieces up over a season.

![Line chart of the Knicks' chance to win Game 4 of the 2026 NBA Finals. It starts at 50 percent, sinks to the low single digits in the second and third quarters, swings up and down in the last two minutes, and jumps from 9 to 92 percent on OG Anunoby's tip-in.](win-probability.png "The low point was 1.5 percent, when the Knicks were down 29 in the third quarter.")

Timing is what sets it apart from most stats. Big moments in close games count the most, good plays and mistakes alike. Anunoby also dunked in the third quarter, with the Knicks down 27. That moved their chance to win by less than a tenth of a percentage point. The box score counts both baskets as two points.

I didn't invent WPA. Two brothers, Eldon and Harlan Mills, used the idea in [a 1970 book](https://sabr.org/journal/article/player-win-averages-1946-2015) to score every at-bat of the previous baseball season. People have since done it for [football](https://www.advancedfootballanalytics.com/2010/01/win-probability-added-wpa-explained.html), for [basketball plays](https://www.inpredictable.com/2014/01/nba-player-win-probability-added.html), and for [basketball lineups](https://arxiv.org/abs/1604.03186). The NBA has [its own version](https://www.nba.com/news/leverage-stat-explainer), too.

I got into WPA after seeing charts on Twitter that added up win probability by coach. I thought my version was new until I found [ESPN's](https://espnanalytics.com/nba-wpa_net). It looks like theirs came first.

The two agree on eight of the top 10 players so far this season, and Victor Wembanyama leads both. ESPN splits each player's total into offense and defense. Mine is one number. It combines the plays a player makes with what happens the rest of the time they're on the floor. Then it takes their teammates out of it.

## How it's calculated

It starts with the win probability model. For the NBA, it learned from 15 seasons of games how often teams win from a given spot. From there, WPA takes four steps.

The first is an even start. Every game is scored as if the two teams were 50-50 at tip-off. Otherwise, players on great teams would get shortchanged. A team that starts the night at 90 percent can only go up 10 from there, and it can fall 90.

The second is credit for plays. The players named on a play get a set share of the change. Steals, blocks, and free throws count in full. Most other plays, like an unassisted basket or a turnover, count half. On an assisted basket, the shooter and the passer get a third each. I picked those shares by [testing](https://github.com/mkearney/hoop2vec/blob/main/research/wpa.md) how well different sets predicted games I'd held back.

So Anunoby got half of those 83 percentage points for the tip, or about 41. Nine seconds earlier he'd blocked a De'Aaron Fox layup, and that was worth another 15.

The third is opponents. It's easier to score on a bad team, so the credit gets adjusted for who each player faced. That barely matters in the NBA. It matters a lot in college, where schedules are all over the place.

The fourth is everything without a name on it. A good screen never makes the box score, and neither does a drive that pulls in two defenders. They change the chance to win anyway.

So WPA looks at every stretch where the same ten players were on the floor and how much the win probability changed. Then it runs a regression, which is a way to untangle things that happen at the same time. Each player starts with the credit from their own plays. The regression moves them up or down from there, based on what their lineups did and who else was out there.

That last step keeps players from getting credit for good teammates. Say you just split every change evenly among the five players on the floor. That would put Julian Champagnie of the Spurs second in the NBA last season. He played 59 percent of his minutes next to Victor Wembanyama, who'd be third. After all four steps, Champagnie falls out of the top 40.

The NFL version follows the same plan with [different shares](https://github.com/mkearney/hike2vec/blob/main/research/wpa.md). On a pass, the quarterback gets half and the receiver gets a quarter. What's left goes to the offensive line, split mostly by how many snaps each lineman played.

It's a lot harder to separate teammates in football. A starting line plays nearly every snap together. Penalties and sacks help tell linemen apart. A penalty counts in full against the lineman who committed it. A sack counts most against the linemen who were probably blocking the player who got it.

## What the number means

Zero is an average player. (In the NFL, it's an average player at the same position.) A season total of +1.00 is 100 percentage points of win probability, or one win more than an average player would've added in the same minutes.

It works out to a win because of how games add up. Both teams start at 50 percent, and one of them finishes at 100. So a win moves a team up 50 percentage points, and a loss moves it down 50. Turning one loss into a win is worth 100. Add up a whole season, and you get a team's wins above .500. The Thunder went 64-18 last season, which is 23 wins better than 41-41. Their players' totals add up to about 17 of those 23, because the regression holds back credit it can't pin on anyone.

A player can still add a lot in a loss. DeMar DeRozan hit a jumper in Portland last December that put the Kings up by one with four seconds left in overtime. Their chance to win went from about 40 percent to 79 percent. Then Deni Avdija made two free throws for the Blazers, and the Kings lost 134 to 133. DeRozan added more than 60 percentage points that night. The Kings as a team still finished at minus 50.

It also helps to look at totals per game. Shai Gilgeous-Alexander led the NBA last season at about +13, or 13 wins more than an average player, playoffs included. He played 83 games, so that's about 16 percentage points a game. It's like starting an even game with a 66 percent chance to win instead of 50. Anunoby was at about 3 a game in the regular season and 14 in the playoffs.

WPA captures what happened and how much it mattered. It's not as good at saying what comes next, because the timing of a play says little about how good the player is. Anunoby's regular season the year before came out about a percentage point a game below average.

It doesn't know the stakes, either. The same tip on a Tuesday in January would've counted exactly as much.

You can find WPA on [hoop2vec](https://hoop2vec.net/), my basketball ratings site, for the NBA, the WNBA, and men's and women's college. It's on [hike2vec](https://hike2vec.com/) for the NFL. The NBA numbers go back to 2007-08. The best season so far, playoffs included, is LeBron James in 2008-09 at about +18. NFL totals run smaller because the season is shorter. The best there since 2013 is Patrick Mahomes in 2022, at about +3 in 20 games.
