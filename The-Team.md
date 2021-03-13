## The Team. Lofi "card like" mobile game for casual office fun.

> This is concept version 1. Seems right now, it would be interesting to check out a more real-time approach (as this below is very turn based and maybe a bit static. Semi Real-time could be based on production happening real time, workers moving around and incidents happening as time goes by... could still be drag drop, but more interactive and more direct view of what other teams (other players) are doing.

> Possible evolution: The Incubator. Every player is a small startup office part of the same space. Buy Stock in each other. Workshops. Interns. One wins and becomes a major multi million thing, the others have to get a 9-5.

Each player represents a team, team name and icon. But we work in the same organization (3-5 maybe more teams total) can join one game (organization). Teams are on the same side (or are we).
Style: Outdated/retro office layouts. "Archive cabinet team". Support teams support team. Lost-and-found offices. Central Heating team.

Goal: teams aim to get the most deliveries and earn the most value for the company: The CEO gets millions, a new house and you get a facebook post (value win) OR the teams is so great that you break out, build your own start-up and drive the old company bankrupt (happiness win). Also awards for different attributes: most lazy award (produced least), you had a good life. Most mischief award. 

Graphics is lofi 2d retro 8bit and to avoid/limit animations most things happening to team members are shown as thinking clouds above characters with either thumbs up if OK, down if angry/in conflics, happy if enjoing foosball, virus symbol if sick and so forth.

You can scroll to see other players office layout as well (worker placement), although you don't see their tactics/cards or attributes.

### Main turn actions (worker placement)
![](https://raw.githubusercontent.com/tkjelsrud/theteam/main/wireframes/mainscreen-wire-1.png)
Choosing actions (placing team members) within ~20 seconds (game configurable): balancing production vs coordination (a form of defence) vs tactics/mischief (offence). Some work tasks may require help from other teams.

Main screen is shown as a table or simple 8bit office layout, you drag/drop 3-4 team members to the areas (columns/rows). Everyone starts with the normal columns: management, production (more than 1 can be here). New columns can appear because of events.

**Column 1: Management**, does not directly create value but gives some benefits. Works as a kind of defence, if nobody is on the management post, you are more vulnerable to negative effects.

**Column 2: Production**, place team member here to earn value points "deliver packages" end of round (1=2p, 2=3p, 3=4p). This is the standard choice.

**(Option; Column 3, 4 Support, Slack)** Not sure, additional columns to indicate other type of work that may not be required (support), but can lead to customer outrage if not covered long term. Slack would be happiness increment column (no production).

**0-2 Additional columns** can be Major deliveries or Crisis or Security incidents that has to be "resolved" or consequences. Additional columns can also be meetings, absense or events that "lock" one or more team members in so they are not usable this round. Very bad crisis may also overwrite production column, indicate that you cannot do normal work (also uses less space so even more bad stuff can be present).

**2x Tactics/cards area** (cards, will change over time), these give you bonuses or affect play. They shift after 1-3 turns, or you can "trash" it and a new appears next round. Other fixed options: offer assistance (you lend a person out to other team).

### End-of turn calculation/status and event
After all action. A quick animation scrolls through 5-7 days week. The days represent work done and some crude animations, but need not have any other effects as actions are week based. End-of-week production is summarized and a performance/calculator screen with managers are shown. Are they happy or do they need to take action...? Next round (work week) begins with the management decision/praise if any.

No major events. Your teams did ok. Mng did not intervene, but you got no praise either. However, this triggers major/external event (should probably be default, what happens most often).

**External or Neutral event** (this happens if no other event triggers, eg every round = one event?). These events trigger happenings but may not be very positive or negative (at least not short-term). Other reason for neutral event is if the players columns are already filled with mng decision issues
* Technology. Office now has internet. Event that give permanent bonus or adjustment.
* Non-events, typical everyday stuff masked as a major event, has no real effect but gets everyone's attention
* Major weather events
* Major financial events
* Virus outbreak (one or more team) gets virus after 1-3 rounds

**Top Mng decision:** when top management intervenes, its never good. THis happens because overall performance is low, or because negative effects are cascading. Mng decisions can affect all teams and always require results. "Major deliveries" require several/cross team effort.
* Major deliverable, can be good, but pressure is on, if you don't get help and deliver, you get issues (-hap). One team is lead on this, and if you have already pissed off other teams, maybe they wont pitch in. The main team gets most of the damage. If resolved, gives most bonus to main team, some to helping teams. Typical 2-3 teams work together. If 5 players total, this does not involve everyone. A player cannot be responsible for more than one major, but several majors can be in play if "space".
* Meaningless work, 1 person is now locked in this column sorting paper clips for 1-3 rounds (basically, he is useless, no production)
* Performance reviews, similar to above, 1 person spend 1 day in HR
* Pay cuts "except management", happiness decreases
* The reorg, this is really bad and disruptive, can lead to absence or burnouts

**Mng praise** ("smacks" on top of mng decision, signaling it overrides the negatives for your team)
* Like decision, but more positive. Only for the team(s) that did something well. Will also protect them from negatives in above decision. Reason for getting praise instead of decision can be "helping out" (mng always notises) or being the most productive.

### Additional specification

Attributes "tags" shown on a players main screen, can affect results this round, and some effects can be transmitted to other teams
* Inspiration, +1 happiness every round
* Conflicts, -1 happiness every round, if in meetings/helping out/workshops, spread to other teams
* Sickness/virus, like conflicts can be transmitted
* Ponzi schemes or scams, similar like above, negative and can be transmitted, reduces production in teams
* The intern, team now has +1 person 1-3 weeks (temporary)
* Reorg, -1 happiness every round, ...

Triggered events, based on all teams performance
* Low/no production "weakest link": 1+ team has 0 this week, %chance for mng decision & -1 happiness (all teams)
* Low/no happiness: 1+ team has 0 this week, % 1 absent|sick
* High production, but low happiness "Long hours", the total product is good but its taking its toll. Total production is over X, mng praise + possible burnouts
* "No one at the wheel" 1+ team playing without managers, % change to get mng decision, +1 hap

Tactics (cards, exchangeable over time)
* New supplies (different versions: Fax machine, pc, whiteboard, automatic stapler). Place here to unlock/install an improvement to production for x rounds (2-3 typically). Shown with icon in the production column with + icon indicating you now have a bonus going forward.
* Negative "supplies", effects on your team either gotten by events or by other players that affect your production column negatively
* Water-cooler, 1 person from every team is stuck all day discussing and chatting. Teams with management excluded
* Vending machine, +2 hap / round
* Sleep under desks (heavy), +3 product, -2 happiness, possible burnouts
* Foosball, happiness +2
* Home office, prod +2, hap +1, not affected by sickness
* Office politics, ...
* Offer assistance, -1 person (1 week), spreads affects, get inspiration +1 happiness
* The meeting, placing 1 person here means 1-2 other people get dragged out (from other teams). Basically its negative but affects other more than yourself (but needs to be disruptive enough to be useful, maybe target most producing teams?)
* The workshop, like meeting but 2 people from every other team (heavy card)

Concepts
* Absense or leave, typically if happiness is low or other events, means you loose a person for 1 round
* Burnout, like absense but even worse, 3 rounds, should be experienced as a heavy burden
* Meaningless work (mng decision), you have to work it (one gets stuck 1-2 weeks)
* Virus, affect to yourself (and other team?), sick members get temporary leave
* The agile framework, now everything is better, and leads to workshops
* Software delivery that has a lot of bugs, "donate it" to other teams to make them resolve it 
* Mngt Consultants, when linked to a team; go in and create powerpoints, creates meetings and disturb work
* Outsourcing, people scared, recudes happiness
* Espionage, offer assistance, taking credit, steal from teams (production or inventory or office supplies)
* Office rage, destroy other team inventory (pc or perk)
* Office romance, between teams, (you loose a person, but so does other team, 1 round they are making out), who is completely random
* Steamy office romance, other person looses 2 rounds (heavy)
* Digital fails, unable to use tools, now on paper, loose production
* Cyber attacks, malware, gave away passwords


* Offer assistance, temporary give dude to other player, that player gets production (but can get diseases, or spied), lead decision: can reject send home if sick (and someone is managing/protecting) if no manager the person is in the other persons team this round.
* Corporate required training, one person sent away 1 round

https://www.shutterstock.com/image-vector/office-furniture-equipment-pixel-art-old-1146576368?irclickid=VLe1AdVGRxyOTotwUx0Mo3EAUkEV1%3ASAC2Yt1U0&irgwc=1&utm_medium=Affiliate&utm_campaign=Viglink%20Primary&utm_source=27795&utm_term=&c3ch=Affiliate&c3nid=IR-27795
