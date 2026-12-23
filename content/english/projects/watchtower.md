---
title: Watchtower
description: An AI agent that watches charging and solar sites, waits out false alarms, and writes one good ticket when a fault is real.
layout: watchtower
images_folder: images/watchtower
prototype: prototypes/watchtower.html

hero:
  badge: AI agent
  heading: Watchtower
  text: "An AI agent that watches charging and solar sites all day and night. It waits out false alarms, and writes one good ticket when a fault is real."
  who: Designed for companies that run thousands of street chargers.
  button: Break a site
  hint: "Or tap any light. Half an hour takes three seconds here."
  tally: [went quiet, came back alone, need a person]

facts:
  - { label: My part,     value: Product design, note: "And a working demo" }
  - { label: For,         value: Control rooms,  note: "People who watch many sites at once" }
  - { label: It watches,  value: Chargers and solar, note: "Car chargers and solar farms" }
  - { label: Stage,       value: Working demo,   note: "Real logic, made-up sites" }

today:
  title: One fault, the long way round
  lead: "An example day. A car charger stops working in a garage."
  items:
    - { time: "10:02", title: It stops, text: "Nobody is told." }
    - { time: "10:40", title: Someone notices, text: "Short drop or real fault? They can't tell yet." }
    - { time: "13:15", title: Someone types a ticket, text: "“Charger not working.” That's all it says." }
    - { time: "16:30", title: A technician arrives, text: "The part they need isn't in the van." }
    - { time: Another day, title: They drive back, text: "The charger has been down the whole time.", bad: true }
  stat_big: "36%"
  stat_text: "of charger outages need more than one visit. Those take 32 days to fix. With one visit, it's 7."
  stat_note: "The days are medians, the middle value, from ChargerHelp's 2026 EV Charging Reliability Report. ChargerHelp is a repair company, and this is its own data."

ticket:
  title: What should the ticket have said?
  before_label: Typed in a hurry
  before: Charger not working.
  before_gaps: [Which one?, Since when?, Has it happened before?, What should I bring?]
  after_label: Written by the agent
  after_title: Charger 01, connector 1 is faulty
  after_place: Eastcombe Point
  after:
    - { q: Since when?, a: "Down at 04:40. Checked again at 05:10. Still down.", from: The charger }
    - { q: What is it?, a: "The energy meter reads nothing. Usually the meter module.", from: The fault code }
    - { q: Has it happened before?, a: "3 faults in 13 weeks. Send the part, not just a look.", from: Past records }
    - { q: Is anyone on it?, a: "No open ticket, no planned work.", from: Open tickets }
    - { q: What should I bring?, a: "Meter module, meter cable.", from: The parts list }
  note: "From the demo. The site is made up."

flow:
  title: Knowing when to do nothing
  lead: "Writing tickets is easy. The skill is in not writing them. Watch it work through six calls."
  queue_title: Coming in
  draft_title: Draft ticket
  draft_fields: [Where, Down since, History, Bring]
  note: "A replay of the demo's rules on made-up sites. The waiting is sped up."
  # Each line is one thing the agent does. "say" is what it is thinking, "found" is what comes back.
  # "wait: true" runs the clock on. "fill" writes that field of the draft (1 to 4).
  cases:
    - name: A real fault
      at: "04:40"
      where: Eastcombe Point, charger 01
      fill1: Eastcombe Point, charger 01
      lines:
        - { do: Check open tickets,  found: None open,             say: "Charger 01 went quiet. Is someone already on it?" }
        - { do: Check planned work,  found: Nothing booked,        say: "No ticket. Maybe it's planned work?" }
        - { do: Wait half an hour,   found: "05:10",  wait: true,  say: "It could be a short drop. I'll give it time." }
        - { do: Look again,          found: Still down, bad: true, say: "Time's up. Is it back?", fill: 2, text: "04:40, still down at 05:10" }
        - { do: Read its history,    found: 3 faults in 13 weeks,  say: "This one is real. Has it happened before?", fill: 3, text: 3 faults in 13 weeks }
        - { do: Find the parts,      found: Meter module and cable, say: "It keeps happening. They'll need the part.", fill: 4, text: "Meter module, meter cable" }
      end: ask
      last: "The draft is ready. This part isn't my call."
      big: One ticket
      text: "It waited, looked again, and wrote it all down. Then it asked a person."
    - name: A short drop
      at: "07:05"
      where: Fallow Court, charger 02
      fill1: Fallow Court, charger 02
      lines:
        - { do: Check open tickets,  found: None open,             say: "Charger 02 went quiet. Is someone already on it?" }
        - { do: Check planned work,  found: Nothing booked,        say: "No ticket. Maybe it's planned work?" }
        - { do: Wait half an hour,   found: "07:35",  wait: true,  say: "It could be a short drop. I'll give it time." }
        - { do: Look again,          found: Charging again, good: true, say: "Time's up. Is it back?" }
      end: none
      last: "It's back. Nothing to do here."
      big: No ticket
      text: "It came back by itself during the wait. Nobody was disturbed."
    - name: Planned work
      at: "09:00"
      where: Jessop Quay, charger 01
      fill1: Jessop Quay, charger 01
      lines:
        - { do: Check open tickets,  found: None open,             say: "Charger 01 is switched off. Is someone already on it?" }
        - { do: Check planned work,  found: "Maintenance until 14:00", good: true, say: "No ticket. Maybe it's planned work?" }
      end: none
      last: "They switched it off on purpose. I'll leave it."
      big: Skipped
      text: "Someone is already there, working on it."
    - name: The whole site is down
      at: "09:00"
      where: "Garrick Mews, everything"
      fill1: "Garrick Mews, the whole site"
      lines:
        - { do: Check open tickets,  found: None open,             say: "Everything went quiet at once. Is someone already on it?" }
        - { do: Check planned work,  found: Nothing booked,        say: "No ticket. Maybe it's planned work?" }
        - { do: Wait half an hour,   found: "09:30",  wait: true,  say: "I'll give it time to come back." }
        - { do: Look again,          found: Nothing answers, bad: true, say: "Time's up. Is any of it back?", fill: 2, text: "09:00, still down at 09:30" }
        - { do: Read its history,    found: Same outage twice before, say: "All of it is down, so this is one problem, not two.", fill: 3, text: Same outage twice in 13 weeks }
        - { do: Find the parts,      found: Power supply and modem, say: "It's usually the power or the mobile link.", fill: 4, text: "Power supply, modem, spare SIM" }
      end: ask
      last: "One draft for the whole site, marked Most important. Your call."
      big: "One ticket, not two"
      text: "One for the site, marked Most important. Not one for every connector."
    - name: Already has a ticket
      at: "11:20"
      where: Eastcombe Point, charger 01
      fill1: Eastcombe Point, charger 01
      lines:
        - { do: Check open tickets,  found: T-1043 is open, good: true, say: "This one again. Is someone already on it?" }
      end: none
      last: "A technician has it. A second ticket would only confuse them."
      big: No second ticket
      text: "One fault, one ticket."
    - name: Keeps dropping in and out
      at: "11:20"
      where: Kelby Green, charger 01
      fill1: Kelby Green, charger 01
      lines:
        - { do: Check open tickets,  found: None open,             say: "Charger 01 is slipping again. Is someone already on it?" }
        - { do: Check planned work,  found: Nothing booked,        say: "No ticket. Maybe it's planned work?" }
        - { do: Look back two hours, found: Third drop today, bad: true, say: "I've seen this one before today." }
      end: none
      last: "It isn't down, but it isn't well. I'll flag it for a person to watch."
      big: Flagged
      text: "Marked “Needs attention” on the screen. No ticket."

wait:
  title: "How long is long enough?"
  lead: "Ask too soon and people drown in tickets. Ask too late and a broken charger sits there. Drag to try it."
  label: Wait before asking a person
  unit_people: tickets for a person to read
  unit_gone: of them fixed themselves
  start: 3
  # From running the prototype's day with 600 sites, once for each wait.
  points:
    - { wait: No wait,    asks: 627, gone: 521 }
    - { wait: 5 minutes,  asks: 488, gone: 384 }
    - { wait: 15 minutes, asks: 214, gone: 112 }
    - { wait: 30 minutes, asks: 106, gone: 6 }
    - { wait: 1 hour,     asks: 104, gone: 5 }
    - { wait: 2 hours,    asks: 95,  gone: 10 }
    - { wait: 4 hours,    asks: 64,  gone: 4 }
  say:
    - "Everyone gets called about everything."
    - "Still mostly noise."
    - "Better. Half of it is still noise."
    - "The sweet spot. The noise is nearly gone."
    - "Almost no change, but faults wait twice as long."
    - "Real faults now sit for two hours."
    - "Quiet, but some real faults are never raised."
  note: "One made-up day, 600 sites. I set most short drops to end within 20 minutes, so real data will move this. The demo waits 30 minutes for chargers and an hour for solar."

try:
  title: Run the control room
  lead: "This is the real thing, running on made-up sites. One day plays in about 35 seconds."
  button: Start the day
  open: Open it full screen
  tips:
    - { title: Take a site offline, text: "Demo, then “Take a whole site offline”." }
    - { title: Read a briefing, text: "Press Briefing on any draft before you approve it." }
    - { title: Ask it why, text: "Open Chat and ask about any site by name." }

scale:
  title: "50 times the sites. 15 times the questions."
  lead: "It only looks when something changes, so quiet sites cost nothing. Same day, three sizes."
  sizes:
    - { sites: 12,  read: 127,  faults: 36,  asks: 7,   never: 1 }
    - { sites: 120, read: 901,  faults: 152, asks: 36,  never: 27 }
    - { sites: 600, read: 4011, faults: 634, asks: 104, never: 162 }
  rows: { read: Changes it read, faults: Faults it saw, asks: Times it asked a person }
  never: "Sites that never needed a look all day:"

calm:
  title: 600 sites, one calm screen
  image: six-hundred.webp
  alt: "Watchtower with 600 sites: most dots are green, and 26 drafts are grouped by importance"
  items:
    - { title: Trouble floats up, text: "In every region, red sites come first." }
    - { title: Names stay hidden, text: "Hover over a dot to see which site it is." }
    - { title: Drafts are grouped, text: "Most important on top. Approve a whole group at once." }

people:
  title: The agent works. People decide.
  can_title: It can do this alone
  can: ["Read a site's status, history and parts", Wait and check again, Write a draft, Take back a draft if the site recovers]
  ask_title: Only a person can do this
  ask: [Approve a ticket, Turn one down, Approve a whole group, Choose how often it runs]

cost:
  title: Quiet sites cost nothing
  lead: "AI is billed for what it reads and writes, so the bill follows how often it looks. Drag to add sites."
  label: Sites watched
  start: 1
  sites: [100, 600, 1000, 5000, 10000]
  # Per site, per day. 96 is every 15 minutes. 2.0933 is 1,256 looks at 600 sites, from the prototype's day.
  rows:
    - { name: Look at every site every 15 minutes, looks: 96 }
    - { name: Look only when something changes, looks: 2.0933, mine: true }
  per_look: 0.014
  unit: a day
  less: "46 times fewer looks, for the same faults."
  note: "My estimate, for the AI only. Each look reads about 9,000 tokens (small pieces of text) and writes 1,000. I used Claude Haiku 4.5's list price, $1 per million read and $5 per million written. How often sites change comes from one made-up day."

hurdles:
  title: The hard parts
  lead: "What could stop this working on real sites, and how I'd get past it."
  hard: The hurdle
  plan: My plan
  items:
    - { title: Some sites say nothing, text: "The agent only knows what a site reports.", plan: "Start with sites that already send good data. Show the rest as “not answering”, and never guess." }
    - { title: Too much to approve, text: "104 drafts a day is a lot of reading for one person.", plan: "Group them first. Then let the low-risk ones through alone, once people have agreed with enough of them." }
    - { title: The wrong wait, text: "Every charger type recovers at its own pace.", plan: "Start at 30 minutes. Then set the wait for each type from its own history." }
    - { title: People don't trust it yet, text: "One bad ticket and they stop reading.", plan: "Drafts only at first. It has to get 9 out of 10 test cases right before it goes further." }

proof:
  title: The numbers I'd hold it to
  lead: "The demo sets the bar. A small trial with one operator would show whether it holds."
  now: In the demo
  goal: In a trial
  items:
    - { name: Faults that never bother anyone, now: 83%, goal: "8 in 10, or better" }
    - { name: Tickets that turn out to be nothing, now: 6 in 106, goal: "Fewer than 1 in 10" }
    - { name: From fault to a full draft, now: 1 hour, goal: "Under an hour" }
    - { name: Outages needing a second visit, now: Not tested, goal: "Below the industry's 36%" }
  note: "Demo numbers come from one made-up day with 600 sites. The 6 in 106 is with a 30-minute wait."
---
