---
title: "Why is my data engineer at the cloud engineer's daily stand-up?"
date: '2026-12-14T21:00:00+01:00'
draft: false
cover:
  hidden: false
  hiddenInList: false
  hiddenInSingle: false
  image: "cover.jpeg"
  alt: "An Australian Football game"
  relative: true
---

You are sitting at the daily stand-up.

A data engineer gives his update: “I am working on the data backfill for project X. No blockers. It will be ready today, and I will check with the requesting team to confirm the task is done.”

Next, the cloud engineer gives his update: “I am working on fixing the CD pipeline to deploy a Docker container for the new backend of project Y. No blockers. I will be done by tomorrow evening.”

Wait.

This is wrong and should not happen.

Both are wasting their time here, as their colleague’s work does not concern them.

They are working on different projects, X and Y. Neither has the context of what is going on in the other’s project. But most importantly: the two team members have very different jobs. They are not interchangeable. As a manager, I cannot switch tasks between them because they require different skill sets.

The same thing happens at sprint launch, where no common sprint goal can be defined for both. And during backlog refinement, half the team will just dabble in other tasks instead of focusing, whenever tickets outside their scope are being refined.

Add this up, and with more than two team members, hours get lost.

But why did this situation happen in the first place? Why did two people with different goals and topics end up sitting in the same meetings, both losing precious time?

## Reasons

It boils down to a few things: specialist roles, budget, company size, org chart rules and misapplied good ideas.

A lot of companies use Scrum or some mix of “agile” setups.

In that context, a “standard” team would be made up of a product owner, a tech lead and team members who share a common goal and tech stack. Maybe there is also a Scrum Master and a QA engineer in that team. Ideally, they work on a single product to avoid the high cognitive load that comes with context switching. The team would also share a common backlog.

I believe there is a sweet spot for the standard team to exist. In general, you are never in that sweet spot, but often somewhere in between.

But then you need a data engineer or two to work on the product. A few cloud engineers to deploy things. A database engineer? An SRE? 

Now, because the budget is not infinite, you will only have one of each of these specialists in your company. There needs to be a critical mass of people to create a dedicated team. At least 2, ideally 3.

So most of the time, we end up with mixed teams that have nothing in common. The only thing they share is a manager, and maybe projects that are functionally close to each other. Maybe they will work on the same product, if you are lucky.

Now let’s say the company grows. Maybe more people get added somewhere. We can now split teams by topic. Data engineers can form a data team. The cloud engineers might form a platform team. And so on.

But then the company gets split into two business lines, A and B. Business line B adds a new dev team that needs data engineers, so it hires one more. That person will not join the 3 others in business line A, because these are two different budgets. So that data engineer now sits alone somewhere in business line B, and gets attached to whatever team he can fit into.

HR or upper management also often have rules about how many people a manager should have. Too few and the position is “not worth it”, too many and the manager is overloaded. So instead of creating a new team for two specialists, they get attached to an existing manager who has some free slots. The team is shaped by the org chart, not by the work.

Sometimes the reason is a misapplied good idea. For example, “build cross-functional teams” is good advice. But cross-functional means having all the skills needed to deliver one product together. It does not mean putting people with different skills in the same team and hoping it works. When the shared product is missing, you get a mixed team, not a cross-functional one.

## Solutions

I have explored some solutions to fix this. None is perfect.

One of them was an idea from a former boss of mine: upskill everyone in your mixed team so they become interchangeable.

I am not saying it is impossible: you can try to find a common base. For example, if you are a cloud-oriented team, upskilling everyone in infrastructure as code and CI/CD can work to a certain extent.

But upskilling takes time. A lot of it. And you are basically asking people to do three different jobs for the same salary.

I would not recommend that strategy unless you actually plan to let someone grow into a new role. For example, a Python developer who wants to become a cloud engineer or a database engineer, and is ready to leave day-to-day Python coding behind.

Another approach I am taking now is to split my team’s rituals and backlog: one for the cloud engineer, one for the data engineers, and so on. One backlog per role. No overlap.

This allows for one backlog refinement per role. For the team, this can free up almost an hour per week. For the backlog owner, it might mean a bit more backlog refinement and context switching, but this only affects one person, and backlog refinement is his job anyway.

If the team is fewer than 5 members: daily stand-ups, retrospectives and sprint launches can be done together. Even if topics diverge, it is still efficient for sharing information and for having a short moment where all team members get together.

If it is between 5 and 8: maybe consider doing some of these rituals separately.

If your team grows beyond 8 (the “two-pizza team”, a good rule of thumb for maximum team size): congratulations, you now have two teams. Please split your team completely and get the change made official in the org chart.

Finally, if you are in a position where upper management listens to you: keep lobbying for bigger reorgs that cross team boundaries. Maybe give them the book Team Topologies for Christmas, as a way to spread new ways of seeing things.

Since I split the backlog, I have received positive feedback from team members about the time it frees up. In my case, as I own the backlog, I also spend more time with individuals refining tickets, which has slightly increased delivery velocity. My calendar is fuller now, but my team’s is lighter. If I could lobby for new people to join my team, it would now be product owners who could own the backlogs of the different sub-teams, to free up my time.

## Conclusion

If you find yourself in the situation described here, take a step back and ask yourself whether your team is as efficient as it can be, given its current composition. As a manager, use one-on-ones to get feedback about team composition and time spent in rituals. If the retrospective is a safe space, the team might even bring it up themselves (this has happened to me several times).

Be transparent about the situation within your team. Try changing your rituals. Let the team come up with ideas. Iterate.

Now, you are sitting at the daily stand-up again:

A data engineer gives his update: “I am working on the data backfill for project X. No blockers. It will be ready today, and I will check with the requesting team to confirm the task is done.”

Another data engineer gives his update: “There is a data quality issue in a dataset used by project X, reported by the business team. It looks like a backfill problem. I will double-check it with you today, it might be related to your ticket.”

Way better, isn't it?

----

*Picture: In the 2015 AFL Semi Final at the MCG in Melbourne on Friday, 18 September 2015, Hawthorn defeated Adelaide by 74 points, 21.9 (135) to 8.13 (61), in front of a crowd of 70,879. I was there, and the rules seemed arcane to me. Still, there were clearly two teams on the field, and the object of the game was obvious.*

----

Join the discussion:

Mastodon: https://mastodon.imichka.me/@imichka/117786771203589937

LinkedIn: https://lnkd.in/p/etb7WGua

----

*This post reflects my personal opinions and experience only. It does not represent the views or positions of my employer or any organisation I am affiliated with.*
