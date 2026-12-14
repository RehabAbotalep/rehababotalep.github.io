---
layout: post
title: "Why DevOps?"
description: "From Waterfall to Agile to DevOps: follow one feature through each era to see why DevOps exists and what problem it really solves."
date: 2026-12-14 07:00:05 +0100
categories: [DevOps & Automation, Post]
tags: [devops, agile, waterfall, beginner]
image:
  path: /assets/img/why-devops/devops-loop.png
  alt: The DevOps loop
comments: true
---

## "This is not what I wanted"

Every software team has heard this sentence at least once. Months of work, a feature built exactly as specified, and the customer still isn't happy.

DevOps didn't appear out of nowhere. It's the latest chapter in a long story of teams trying to stop hearing that sentence, and trying to get working software into users' hands faster. To understand why DevOps exists, we'll follow that story from the beginning, and we'll follow one feature along the way: **a password-reset feature for a mobile app.**

## The Journey from Idea to User

Every app on your phone, like Facebook, LinkedIn, or Instagram, went on a long journey from someone's idea to your screen. Every piece of software goes through the same core stages:

1. **Plan:** Understand what users need (requirements) and decide how the software will work (design).
2. **Code:** Developers write the code.
3. **Build:** Turn the code into a package (artifact) that can run.
4. **Test:** Check that it works as expected and catch problems early.
5. **Release:** Make the new version or feature ready for users.
6. **Deploy:** Install that version on the servers where it will run.
7. **Operate:** Keep the software running for users.
8. **Monitor:** Watch how it behaves and how people use it.

Teams always go through these stages. The real question is *how*.

## The Traditional Way: Waterfall

For decades, the common approach was **Waterfall**: finish each stage completely before moving to the next, like water flowing down a staircase.

Imagine our password-reset feature is part of a 15-month project. The team spends months writing requirements and designing the whole system. Then months coding. Then months testing. The customer tries the feature for the first time near the very end.

And that's when they say it:

> *"This is not what I wanted. Our users don't check their email. We needed the reset code by SMS."*

Now the team has to go back to planning, redesign, rewrite, and retest. Months of work, thrown away.

This approach leads to real problems:

- **Slow time to market:** Users wait more than a year for anything usable.
- **Expensive changes:** A misunderstanding found late costs far more to fix than one found early.
- **Late feedback:** The team learns it built the wrong thing when it's almost too late to change it.

![Waterfall vs. Agile](/assets/img/why-devops/waterfall-vs-agile.png)

## Agile: Shorter Loops, Earlier Feedback

In February 2001, seventeen software practitioners met in Snowbird, Utah, and wrote the **Agile Manifesto**. Their message: stop betting everything on a plan written months ago. Build in small pieces, show working software early, and welcome change.

With Agile, teams work in short **iterations** (sprints), usually one to four weeks long. In each sprint, they plan, build, and test a small, working piece of the software.

Back to our feature. In a two-week sprint, the team builds a basic password reset and shows it to users. The feedback comes right away: *"We'd prefer SMS."* Next sprint, they add it. The misunderstanding that cost months in Waterfall now costs two weeks.

Agile closed the gap between **the business** and **the developers**. But it left another gap wide open.

## The Problem Agile Didn't Solve

The password-reset feature is done in sprint 3. Coded, tested, approved. And then... it waits. The operations team deploys once every three months, so the feature sits on a shelf for weeks before a single user sees it.

Why? Because in most organizations, development and operations lived in two separate worlds (and in many companies, they still do):

- **Opposite goals.** Developers were measured on shipping change. Operations were measured on stability, and every change is a risk to stability. One team was rewarded for moving fast, the other for keeping things still.
- **The wall.** Developers finished the code and "threw it over the wall" to operations, who then had to install and run something they had never seen before.
- **"It works on my machine."** The code ran fine on a developer's laptop and failed on the production server: different configuration, different versions, different environment.
- **Blame.** When something broke in production, the conversation became *"your code is broken"* vs. *"your servers are broken"* instead of *"how do we fix this together?"*
- **Big, scary releases.** Because deployments were rare and manual, each one bundled months of changes. More changes meant more risk, which made operations more cautious, which made releases even rarer.

Agile sped up the sprint. It didn't speed up the journey to the user.

> **Agile made development fast, but it didn't make delivery fast.**
{: .prompt-warning }

## So, What Is DevOps?

In June 2009, John Allspaw and Paul Hammond gave a talk at the Velocity conference called *"10+ Deploys per Day: Dev and Ops Cooperation at Flickr."* While most companies deployed a few times a year, Flickr's developers and operations engineers were deploying more than ten times a day by working as one team. Inspired by ideas like these, Patrick Debois organized the first **DevOpsDays** in Ghent, Belgium, in October 2009, and the name **DevOps** stuck.

DevOps is a **culture** and a set of **practices** that bring development and operations together around one shared goal: **delivering valuable software to users quickly and reliably.**

Tools support DevOps, but tools aren't DevOps. A team with a CI/CD pipeline that still throws code over the wall isn't doing DevOps.

In practice, DevOps teams:

- **Automate** building, testing, and deploying, so every change goes through the same reliable path.
- **Ship small changes often**, so each release is low-risk and easy to roll back.
- **Share responsibility** for software in production. Developers don't stop caring once the code is merged.
- **Monitor** everything, so the team finds problems before angry users do.

Back to our feature one last time. With DevOps, the password-reset change is merged, automatically built and tested, and deployed the same day. An hour later, monitoring shows that 5% of reset SMS messages are failing for one mobile carrier. The team spots it, fixes it, and deploys the fix before most users even notice.

## The DevOps Loop

Remember the stages from the beginning? Plan, Code, Build, Test, Release, Deploy, Operate, Monitor.

In Waterfall, they were a straight line, walked once. DevOps connects the end back to the beginning: what you learn from monitoring feeds the next plan.

![The DevOps loop](/assets/img/why-devops/devops-loop.png)

The same stages, now connected in a loop that never stops, and every turn makes the software a little better.

## Agile and DevOps: Better Together

A common question is: *"Does DevOps replace Agile?"* No. They solve different parts of the same problem, and they work best together.

- **Agile** answers: *Are we building the right thing?* Short sprints, close collaboration with the business, and frequent feedback keep the team on track.
- **DevOps** answers: *Can we get it to users quickly and safely?* Automation, shared ownership, and monitoring take every finished piece of work all the way to production.

Each one makes the other stronger. Every sprint, Agile produces small, working pieces of software, exactly the kind of small, low-risk changes DevOps is built to ship. In return, DevOps brings real data from production (how users behave, what fails, what's slow) back into the next sprint planning, so the team's feedback comes from real users, not just demos.

Back to our feature: Agile helped the team discover that users wanted SMS. DevOps got the SMS reset to users the same day, and monitoring caught the carrier problem that no demo would have revealed. That insight went straight into the next sprint.

> **Agile helps you build the right thing. DevOps gets it to your users, fast and reliably.**
{: .prompt-info }

## Key Takeaways

- Waterfall delivers late, so mistakes are discovered late and cost a lot to fix.
- Agile shortened the feedback loop between the business and developers, but delivery to users stayed slow.
- The real bottleneck was the wall between Dev and Ops: opposite goals, manual handoffs, and blame.
- DevOps is culture and practices first, tools second.
- DevOps doesn't replace Agile. Agile builds the right thing in small pieces, and DevOps delivers them and brings real-world feedback back.
- The goal isn't just speed. It's speed **and** reliability, with continuous feedback.