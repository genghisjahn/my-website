---
slug: mfall-1
title: How Mercury Falling Came To Be
date: 2027-01-01
author:
  name: Jon Wear
summary: "How a weather alert service went from SMS-only, to an over-engineered stack in my basement, to one binary and Postgres."
tags:
  - name: claudecode
    slug: claudecode
  - name: weather
    slug: weather
  - name: mercuryfalling
    slug: mercuryfalling
hero:
  src: /images/hero_mfall.webp
  alt: Mercury Falling
css: /css/retro-sci-fi.css
draft: true
---

I finally launched the second version of [Mercury Falling](https://mercuryfalling.net).  Which, as it turns out, is actually the _third_ version but almost no one outside my family ever saw the first version (it was terrible).  Mercury Falling is, by the way, a service that watches weather for specific conditions at a specific time you care about, and when those conditions occur, you get notified.  

At first, as in version 1, the notification was an SMS message.  In fact the entire "app" was SMS messages.  You signed up via SMS, configured your alerts via SMS, chose your time zone, time of alert, alert criteria...all through SMS.  If you kept your head, arms and legs inside the vehicle at all times and stayed strictly on the happy path, it worked.  But maintaining state via SMS isn't easy (as I quickly discovered) plus the UI isn't very forgiving. Let's suppose it "took off" and _tens_ of users used it.  Well, SMS gets expensive at a certain scale.  But I never got to that because it was just too hard to set up.  My daughter who was 14 at the time actually set it up quickly, but no one over the age of 25 could make heads or tails of it.  So it was scrapped.

The second version (that actually had some users) used SMS as a sign up and alert mechanism, but all of the configuration of an alert was done via the web.  That worked well enough.  And I built this thing to SCALE.  I had different binaries for the front end and back end.  I used MySQL for the data store, Redis to cache, RabbitMQ to handle writes and a series of workers to keep it all eventually consistent.  It worked fine, but it was a pain to update.  

Also it ran on a server in my basement so whenever the weather got bad and the power went out, not only did my weather alert service go down (really bad timing) but when the power came back I had to reteach myself how to bring all the various services, docker containers and queue workers back online.  And the Twilio balance would drop to $0 unexpectedly.  I'd give my Twilio(the service that sent SMS messages) account some cash and a few weeks later it would be gone.  When that account ran out of money, no one got alerts and that's how it would be until I put money into it again.  That got annoying.  Plus sometimes one worker would go down and the others would be fine.  For example, login would stop working but the alerts would go out, or vice versa.  

I realized early on that getting an alert on a single weather metric was useful but not _that_ useful.  I had users ask for the ability to specify multiple criteria so that they could know if it's good weather for camping, running, skiing, etc.  There were lots of combinations of weather that a user might want to experience or avoid.  But my database design wasn't great and if I changed the MySQL tables, which was easy enough, I'd also have to change Redis code, API code and code in the various service workers.  It just wasn't going to work.  I leveraged _a lot_ of ChatGPT to get version 2 done.  

I'd say probably a third of it was me coding by hand and the rest pasted in from ChatGPT.  This was back in my copy/paste days.  I did _so_ much copy pasting between ChatGPT's web UI and VS Code.  I didn't really know how to use LLMs at that time.  I just knew they could help me get unstuck and mostly write code that worked if I guided it well enough.  Anyhoo...

I decided to scrap the whole thing and write it anew.  Only this time I wasn't going to overcomplicate things for a service that really wasn't that complicated.  What gave me the courage to do this rewrite? I learned how to use Claude Code.  That was a game changer.

For the third version I decided to have one binary listening on two ports (one for the client request and one for the backend in case I want to have multiple clients later).  I dropped MySQL, Redis, RabbitMQ and docker and did everything in postgres.  There just wasn't any need for all the infrastructure I had in the version two setup.  I also decided to scrap SMS as an alert mechanism and go with just email (using Resend) and push notifications for Progressive Web Apps (PWAs).  I was able to implement magic link logins via email & passkeys as well as the multi-criteria weather alerts, which worked great!  Also, instead of having a user specify each alert criterion, they could instead choose to _describe_ the kind of weather they wanted to be alerted about and a cheap LLM would build the alert entry for them, done!

There were parts of the version 2 "wheel" that I didn't want to reinvent, so I created a subdirectory called "version_1" (really version 2) in the new repo and pointed Claude Code to that from time to time whenever I wanted to pull something from the old version.  Development took about one month to go from start to finish.  

I would converse with Claude Code and have it create GitHub issues.  I'd have a session of designing features and then I'd go and review them in GitHub.  There would be some back and forth with the model as I weighed the pros and cons of features and designs.  Once I felt good about the ask in the issue, I'd turn Claude Code loose on it.  It would pull main, make a branch, do the implementation and create a pull request which I would review.  

The previous version relied on Amazon ads for income and that netted me exactly zero dollars because no one bought anything via those ads.  So this time I ditched the ads, gave a 30 day trial with no CC upfront and offered this much better service for $20/year.  In fact, here are all the new features:

Alerts
- Combine up to 10 conditions from 16 metrics. Previous version had 11 fixed single-metric types and two beta presets
- New metrics! Air quality, air pressure, visibility, rain, snow, precipitation type and wind direction
- Immediate alerts tell you about rain or snow in the next two hours. They also use radar (kinda like Dark Sky from back in the day)
- Write an alert in plain English
- Limit an alert to a part of the day, such as mornings
- Pause an alert or give it a private name

Delivery
- Web push and email replace SMS
- Each alert has a calendar (ical) feed.  This is one of my favorite features.  It shows weather blocks alongside my other calendar entries so I can see if weather will be good/bad for a specific event.
- Each alert email has a one-click unsubscribe link

Locations
- Save locations
- Search by address or place name, and move a pin on a map. Previous version used ZIP codes only

Account
- Log in with a passkey, or with an emailed magic link. The email also has a 6-digit code, in case you'd rather type it in.
- Sign out all other devices.
- Stripe subscriptions and free trials replace the Amazon ads from before.

Public pages
- City weather pages show records.  Here's one for [Philadelphia](https://www.mercuryfalling.net/weather/philadelphia-pa).
- An RSS feed and Bluesky posts report unusual weather
- Each alert page has a day-by-day grid and a QR code.  Here's one of mine: [Snow or Freezing Rain](https://www.mercuryfalling.net/a/9ksqg6)

Anyway, it's up and running now on a small server in the cloud.  That's right, the service keeps on running even if I lose power!  So that's Mercury Falling.  It was fun to create.  I find it useful, hopefully some of you will too.