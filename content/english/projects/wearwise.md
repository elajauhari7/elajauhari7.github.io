---
title: Wearwise
description: An app that shows you the clothes you own and picks today's outfit from them.
layout: wearwise
images_folder: images/wearwise

hero:
  badge: Concept
  heading: Wearwise
  text: Wear more of what you own. An app that knows your clothes, checks the weather and picks today's outfit.
  prompt: Pick a morning
  note: This is a scripted demo of the idea, not live AI.
  # "pick" uses the garment names in "rail" below.
  mornings:
    - { say: "Work, hot and humid", pick: shirt chinos loafers, why: "Linen and cotton stay cool. Done before your tea is." }
    - { say: "Family wedding",      pick: kurta trousers loafers, why: "This kurta has waited months for a day like this. No shopping needed." }
    - { say: "Rain all day",        pick: jacket trousers sneakers, why: "Suede stays home. Dark trousers hide the splashes." }
  rail: [shirt, chinos, blazer, kurta, trousers, jacket, knit, loafers, sneakers]

facts:
  - { label: My part,  value: End to end,     note: "Research, product plan and design" }
  - { label: For,      value: Urban India,    note: "Working people, 26 to 32" }
  - { label: On,       value: iPhone and Android, note: "One app for both" }
  - { label: Stage,    value: Concept,        note: "Designed, not launched" }

problem:
  title: The wardrobe is full. The clothes are invisible.
  lead: Picture 50 things on a rail. By my starting guess, only 9 get worn in a year.
  worn: 9
  stats:
    - { big: "82%", text: of clothes go unworn in a year }
    - { big: "15 min", text: a day goes on deciding what to wear }
  note: "These are my starting guesses, not proven numbers. They told me what to look into."

people:
  title: Three people, one morning
  lead: They differ in how they decide, not in what they own.
  items:
    - name: Priya, 32
      job: "Software engineer, Bengaluru"
      wear: shirt
      quote: I have a full wardrobe, but I still struggle to decide what to wear every morning.
      does: Repeats a few safe outfits. Forgets what she bought.
      wants: Decide faster and still look put together.
    - name: Kavya, 26
      job: "Freelance creator, Hyderabad"
      wear: kurta
      quote: I enjoy creating outfits, but I don't always remember everything I own.
      does: Mixes and matches. Buys less, but better.
      wants: Find new outfits in clothes she already has.
    - name: Arjun, 28
      job: "Marketing manager, Mumbai"
      wear: tee
      quote: I don't want to think about what to wear, I just want it to be sorted for me.
      does: Wears the same few things in busy weeks.
      wants: Someone else to do the thinking.

day:
  title: Where the day goes wrong
  lead: I mapped a full day of feelings. Tap a moment.
  start: 1
  # x and y place the dot on the line, in percent.
  items:
    - { time: "6:30", name: Wake up,      x: 7,  y: 38, feel: Slightly anxious, quote: "Ready to start the day, but slightly anxious about the weather.", problem: "The forecast says 28 degrees. It doesn't say what to wear.", idea: Bring the weather to the outfit. }
    - { time: "7:00", name: Get dressed,  x: 28, y: 80, feel: Frustrated, low: true, quote: "I have a closet full of clothes and absolutely nothing to wear.", problem: "Three outfits tried on. Clothes on the floor. The clock is running.", idea: Give one ready answer. }
    - { time: "8:00", name: Work,         x: 51, y: 50, feel: Resigned, quote: "This blazer is too tight for sitting all day.", problem: "It looked right at home. It feels wrong at the office.", idea: Remember how it felt. }
    - { time: "17:30", name: Shopping,    x: 72, y: 54, feel: Hopeful, quote: "Maybe this new dress will be the one I finally feel good in.", problem: "She buys something close to what she already owns.", idea: Carry the wardrobe in her pocket. }
    - { time: "20:30", name: Evening,     x: 93, y: 14, feel: Relaxed, quote: "Home at last. Let's try to plan better for tomorrow morning.", problem: "The ideas she saves never match the clothes she has.", idea: Build looks from her own clothes. }

learned:
  title: What I learned
  items:
    - { big: "See it to wear it", text: "People don't need more clothes. They need to see the ones they have." }
    - { big: "7:00 to 7:30", text: "That half hour is the hardest. If the app helps then, it gets opened every day." }
    - { big: "2.5 hours a week", text: "Spent saving outfit ideas, with no way to try them on what's at home." }
    - { big: "Price per wear", text: "Seeing what each wear costs changes how people value what they own." }

gap:
  title: Good apps. Not made for here.
  lead: I compared three wardrobe apps on what mattered to Priya, Kavya and Arjun.
  apps: [Wearwise, Indyx, Acloset, Whering]
  # yes, some or no, in the same order as the apps
  rows:
    - { name: Reads clothes from a photo,   has: ["yes", "yes", "yes", "yes"] }
    - { name: Suggests by weather,          has: ["yes", "some", "yes", "some"] }
    - { name: Plans for occasions,          has: ["yes", "some", "some", "some"] }
    - { name: Made for Indian clothes,      has: ["yes", "no", "no", "no"] }
    - { name: "Care tips for silk and wool", has: ["yes", "no", "no", "no"] }
  note: "What I found when I did this research. The Wearwise column is the plan, and AI for Indian wear comes in the second version."

rules:
  title: Five rules, stitched in
  items:
    - { title: AI does the work. You confirm., where: Adding clothes }
    - { title: Solve the morning., where: Today's outfit }
    - { title: "Give an answer, not a chart.", where: Suggestions }
    - { title: Never block. Always guide., where: Weather warnings }
    - { title: Built for India., where: Kurtas and sarees }

scope:
  title: What goes in the first bag
  lead: "Everything had to serve one loop. For each idea I asked: if I take this out, does the loop break?"
  loop: [Add clothes with a photo, Get today's outfit, Log what you wore]
  now_title: "Yes. Packed for launch"
  now: [Photo tagging, Wardrobe, Home, Weather card, Outfit builder, Basic stats, Laundry mode, Works offline, First-time setup, Empty screens]
  later_title: "No. Left for later"
  later: [Weekly planner, Untried combinations, Match an Instagram look, Full stats, AI for Indian wear, Mood board, AI second opinion, Packing for trips]

app:
  title: From photo to outfit
  # "y" is how far the screen is scrolled inside the phone.
  steps:
    - { image: prep.webp,    y: 190, title: Get a good photo,  text: "Three quick tips and an example, before the camera opens. A better photo means better tags.", alt: "Tips before taking a photo: lay it flat, find good light, full item in frame" }
    - { image: reading.webp, y: 60,  title: AI reads it,       text: "Category, colour, fabric, season and occasion. You watch each one arrive, so nothing feels hidden.", alt: "The app reading a cream linen shirt" }
    - { image: confirm.webp, y: 70,  title: You check it,      text: "Green tags are safe. Amber tags mean the AI isn't sure, so that's where your eye goes first.", alt: "Green and amber tags to confirm for a cream linen top" }
    - { image: today.webp,   y: 0,   nav: nav-home.webp, title: "One outfit, every morning", text: "It has checked the weather and your wardrobe. Tap “Wearing this today” and you're done.", alt: "Home screen with weather and today's outfit" }
    - { image: today.webp,   y: 475, nav: nav-home.webp, title: A nudge for the forgotten, text: "The week at a glance, and the clothes that haven't left the wardrobe lately.", alt: "Home screen showing the week and clothes that need attention" }
    - { image: picks.webp,   y: 30,  nav: nav-outfits.webp, title: Not feeling it?, text: "There are other looks ready, all from clothes you own.", alt: "Two suggested outfits with match scores" }
    - { image: edit.webp,    y: 100, title: Swap one thing,    text: "Fixed slots for top, bottom, shoes and extras. Change a piece and the match score follows.", alt: "Outfit builder with slots for each piece" }

cost:
  title: The jacket that got cheaper
  lead: "Worn once, this jacket costs ₹3,200 a wear. Drag to wear it more."
  item: jacket
  price: 3200
  start: 1
  max: 40
  unit: a wear
  text: "I put this number in the app because it turns “I should wear that” into a good reason."
  image: cost.webp
  alt: "A list of clothes sorted by cost per wear, from ₹24 to ₹3,200"

choices:
  title: This or that?
  lead: Six choices I had to make. Pick yours, then see mine.
  all: Show all my answers
  hint: Tap one to see mine.
  items:
    - { ask: Someone is about to add their first item., mine: Explain the camera first, other: Open the camera right away, why: "People open the app in bed or on the way to work, not at the wardrobe. A few tips first means better photos." }
    - { ask: How should people build an outfit?, mine: Fixed slots, other: A blank canvas, why: "Slots are quicker at 7 am, and easier for the AI to fill." }
    - { ask: How does the app know the price?, mine: You type it in, other: Link to shops, why: "Shops want you to buy more. This app wants you to buy less." }
    - { ask: "The AI isn't sure about a tag.", mine: Turn it amber, other: Show the exact %, why: "72% sure means little at a glance. Amber says: check this one." }
    - { ask: The outfit doesn't suit the weather., mine: Warn and let them, other: Stop them, why: "Style is personal. It may be exactly what they meant." }
    - { ask: The wardrobe is still empty., mine: Lend some demo clothes, other: Ask for a photo first, why: "Let people see why it's useful before asking them to photograph everything." }

wrong:
  title: When things go wrong
  lead: "No dead ends. There's always a next step."
  items:
    - { icon: tee tee,    title: "Wait, a twin?",       text: "These look the same. Keep both or cancel." }
    - { icon: knit,       title: Everything's in the wash, text: "Tells you why there's no outfit today." }
    - { icon: blur,       title: Blurry photo,          text: "Suggests more light, or lets you type it in." }
    - { icon: shirt,      title: Only one item,         text: "Offers ideas to complete the look, not a full outfit." }
    - { icon: half,       title: Stopped halfway,       text: "Your draft waits. Pick up where you left off." }
    - { icon: hanger,     title: No internet,           text: "Your wardrobe still opens. Suggestions wait." }

look:
  title: Let the clothes be the colour
  lead: "A quiet room for loud clothes. Lots of space, soft shapes, almost no lines."
  items:
    - { name: Oatmeal,  hex: "#F7F5F2", use: Background }
    - { name: Pristine, hex: "#FFFFFF", use: Cards }
    - { name: Charcoal, hex: "#1C1C1C", use: Words }
    - { name: Sage,     hex: "#3D5A47", use: Main buttons }
    - { name: Coral,    hex: "#C4533A", use: Needs attention }
    - { name: Amber,    hex: "#8B6914", use: Please check }

goals:
  title: How I'd know it works
  main: { big: 5 days a week, text: "People log what they wore, by the end of month one. If they do, mornings got easier." }
  items:
    - { big: 3 seconds, text: to decide what to wear }
    - { big: 8 items, text: added on the first visit }
    - { big: 40%, text: "of new people tap “Wearing this today” on day one" }
  not_title: What I'd ignore on purpose
  not:
    - { what: Time in the app, why: Quick is the point }
    - { what: Items added a month, why: Easy to fake }
    - { what: Social shares, why: "Not why it exists" }
    - { what: AI picks accepted without a look, why: "Blind trust isn't good AI" }
  note: "These are goals. Wearwise is a concept, so there are no results to show yet. The next step is a week of real mornings with real wardrobes."
---
