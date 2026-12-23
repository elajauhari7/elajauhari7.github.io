---
title: "Say it. Sorted."
description: "A vision for an AI agent that turns reporting a PayPal problem into a 90-second chat."
layout: agent
images_folder: images/agent

hero:
  heading: ["Say it.", "Sorted."]
  text: What if you could just tell PayPal what went wrong, and an AI agent did the paperwork?
  prompt: "Go on, tell it something"
  note: This is a scripted demo of the idea, not a live AI.
  tries:
    - { say: The sole is torn,           hears: Damaged item,             next: "Asks for one photo. That's all it needs.",                 helper: Listener }
    - { say: It never came,              hears: Missing delivery,         next: "Checks the tracking first, then replies.",                 helper: Checker }
    - { say: "This isn't what I ordered", hears: "Not sure yet",           next: "Asks one question: wrong item, or different from the photo?", helper: Listener }
    - { say: I never bought this,        hears: Possible fraud,           next: "Stops. A person on the fraud team takes over.",            helper: Guard }

facts:
  - { label: My role, value: Lead UX designer, note: "The next chapter of dispute filing" }
  - { label: Status,  value: "A vision, not live", note: "Explored, but never released" }
  - { label: The goal, value: 1 to 2 minutes, note: "Down from about 6 today" }
  - { label: The idea, value: Talk instead of type, note: The AI agent fills in the form }

race:
  title: The form got us to 6 minutes. A chat could get us to 2.
  items:
    - { min: 11, label: Before,   text: A long form }
    - { min: 6,  label: Live now, text: A shorter form }
    - { min: 2,  label: The goal, text: A conversation, ai: true }

work:
  title: So who does the work?
  lead: Even a good form makes the buyer do everything. Flip the switch.
  before: Today
  after: With the agent
  items:
    - { title: Find it,  now: Open the order and pick the item,      next: "The agent already has the order open", ai: true }
    - { title: Name it,  now: Pick a reason from a list,             next: The agent works it out from your words, ai: true }
    - { title: Write it, now: Type out what happened,                next: The agent writes the report,            ai: true }
    - { title: Show it,  now: Guess what to upload,                  next: You take one photo }
    - { title: Send it,  now: Check and send,                        next: "You say yes. Always you." }

story:
  title: Liz's shoes arrive torn. Watch the next 90 seconds.
  lead: On the phone is what Liz sees. Beside it is what the AI is doing.
  helpers: [Checker, Listener, Guard, Writer, Go-between]
  steps:
    - { time: "0:00", image: liz-1.webp, title: PayPal asks first,       liz: "Her shoes arrived today. PayPal checks in before she has to.", who: Checker, ai: "Sees the delivery in the tracking. It's a simple rule, so no AI is needed yet.", rule: true }
    - { time: "0:05", image: liz-2.webp, title: She picks how to answer, liz: "Tap a picture, type it or say it out loud.", who: Listener, ai: "Wakes up. This is the first moment any AI is used." }
    - { time: "0:10", image: liz-3.webp, title: She says it her way,     liz: "\"The left sole is torn.\" No categories to learn.", who: Listener, ai: "Understands that \"torn\" means damaged." }
    - { time: "0:15", image: liz-4.webp, title: It asks one thing,       liz: "Can you show me? If she can't right now, that's fine too.", who: Guard, ai: "Checks quietly for signs of fraud. Nothing looks wrong." }
    - { time: "0:25", image: liz-5.webp, title: She shows it,            liz: One photo is enough., who: Writer, ai: "Waits for the photo. It does nothing until she's ready." }
    - { time: "0:40", image: liz-6.webp, title: She says what she'd like, liz: "Money back, or a new pair? Her choice.", who: Writer, ai: "Adds the photo and her choice to the report." }
    - { time: "1:00", image: liz-7.webp, title: She checks it,           liz: The whole report in three lines., who: Writer, ai: "Turns the chat into a report, then stops and asks if it's right." }
    - { time: "1:30", image: liz-8.webp, title: Done,                    liz: "She said yes, so it's sent. Now she can get on with her day.", who: Go-between, ai: "Sends it to the seller and starts chasing a reply." }
    - { time: "Next day", image: liz-9.webp, title: She picks the fix,   liz: "A new pair or a refund. Or she can ask for a person.", who: Go-between, ai: "Brings back the seller's offer in plain words." }

ways:
  title: I looked at three ways to get there
  items:
    - { icon: plan,  title: A smarter form, text: Fills in what PayPal already knows., gain: Safe and quick to build, lose: You still have to think like PayPal }
    - { icon: chat,  title: A chatbot,      text: Answers your questions.,             gain: Feels friendly,          lose: "It talks, then sends you back to the form" }
    - { icon: agent, title: An agent,       text: Listens and gets it done.,           gain: "You just talk, show and check", lose: "It can be wrong, so it needs limits", pick: true }
  note: "An agent is an AI that takes steps for you, instead of only answering."

helpers:
  title: One voice. Five helpers.
  lead: Liz only ever talks to one assistant. Behind it, each helper has one job and knows when to stop. Tap one.
  voice: PayPal Assistant
  items:
    - { icon: chat,   name: Listener,   job: "Turns \"the sole is torn\" into a type of problem.", uses: The buyer's own words,       stops: Two types of problem fit equally well }
    - { icon: search, name: Checker,    job: Finds the right order and where it is.,                uses: Orders and delivery tracking, stops: More than one order could match }
    - { icon: pen,    name: Writer,     job: Writes the report and adds the proof.,                 uses: The chat and the photos,      stops: "The buyer hasn't said yes" }
    - { icon: route,  name: Go-between, job: Carries offers between buyer and seller.,              uses: Messages and offers,          stops: "Nobody replies, or they can't agree" }
    - { icon: eye,    name: Guard,      job: Watches for fraud and anything unusual.,               uses: PayPal's own risk checks,     stops: "Anything looks wrong. A person takes over" }

wake:
  title: Most of the time, the AI is asleep
  lead: AI costs money and can make mistakes. So simple rules go first, and AI only steps in when it's needed.
  items:
    - { title: The shoes arrive,       text: Delivery tracking says so. }
    - { title: "\"Is everything okay?\"", text: A simple rule sends the message. }
    - { title: "\"Something's wrong\"",   text: "Liz taps, and the agent starts.", ai: true }
    - { title: It waits,               text: Back to sleep until something new happens. }
  again_title: What wakes it again
  again: [Her photo arrives, The shop replies, A reply date passes, She sends a message]

shops:
  title: Big shops don't open PayPal. So the agent goes to them.
  quote: "Our support team handles most of these directly. By the time the platform gets involved, we've already resolved it."
  by: "A large seller, from my research"
  text: "Liz's report lands in the shop's own help desk, with the photo and a suggested answer. Nobody types anything twice."
  image: desk.webp
  alt: A shop's help desk showing Liz's report with a suggested reply
  rules_title: The shop sets the rules once
  rules:
    - { if: "Damaged, under $150", then: Send a new pair }
    - { if: Wrong size,            then: "Swap it, free label" }
    - { if: "Over $500",           then: Ask a person, person: true }

ifs:
  title: Real life gets in the way
  items:
    - { title: "\"The shoes aren't with me\"", text: "She can report now and add the photo later. The agent saves her place and reminds her that evening.", image: later.webp, alt: "Chat where the photo can be added by Dec 18" }
    - { title: "\"Am I too late?\"",           text: "It tells her honestly. If the time has passed, it doesn't leave her stuck. It shows what else can be done.", image: late.webp, alt: "Chat explaining the time to report has passed, with offers of help" }

never:
  title: What it can never do
  lead: Trust comes from the limits, not the clever parts.
  items:
    - { title: Act without a yes,         text: Nothing is sent until the buyer agrees. }
    - { title: Decide who is right,       text: "When two sides disagree, a person decides." }
    - { title: Talk you out of reporting, text: You always have that right. }
    - { title: Handle fraud alone,        text: It goes straight to the fraud team. }
    - { title: "Hide that it's unsure",   text: "It says so, then asks one question." }
    - { title: Trap you in a chat,        text: A person is always one tap away. }

muse:
  title: "And when an AI does the shopping?"
  lead: "A later idea of mine. Say a shopping AI buys the wrong size. Who fixes it? I think PayPal should be the fair referee: the shopping AI owns up, passes on the facts, and nobody has to explain it twice."
  items:
    - { image: muse-1.webp, text: The shopping AI admits it, alt: "Shopping AI saying it bought a size 10 instead of a 9" }
    - { image: muse-2.webp, text: PayPal already knows,      alt: "PayPal Assistant showing the size asked for and the size bought" }

road:
  title: Each step earns the next
  items:
    - { when: Live now, title: Simple rules,              text: Clear choices and direct contact with big shops. }
    - { when: Step 1,   title: It listens,                text: "You talk, it writes. You still press send.",     gate: "Moves on when it's right 9 times in 10" }
    - { when: Step 2,   title: It chases,                 text: It talks to the seller and brings back offers.,    gate: Moves on when no money moves by mistake }
    - { when: Step 3,   title: It works with other AIs,   text: Problems arrive with the facts already attached. }

real:
  title: "What's real, and what's an idea"
  real_title: Real
  real:
    - The form that took 11 minutes, and the shorter one that replaced it
    - "The research behind it: 60 test sessions, 40 interviews and 32 hours of live calls"
    - The seller's quote
  idea_title: An idea
  idea:
    - "The agent, its helpers and every screen on this page"
    - "The times in Liz's story. They're a design target, not a measurement"
    - "The 9 in 10 bar. It's my suggestion"
---
