---
title: Lollipop
description: A small PayPal widget that brings your deals to any shop, and gets more personal as it gets to know you.
layout: lollipop
images_folder: images/lollipop

hero:
  badge: PayPal, 2025
  heading: Lollipop
  text: "A tiny PayPal bar that sits on any shop's website. Tap it, and your deals pop out."
  # The film on the phone plays by itself. One line per scene, with its length in seconds.
  scenes:
    - { text: "You're shopping. A small bar slides in.", seconds: 3.2 }
    - { text: One tap opens it, seconds: 2.8 }
    - { text: Log in and see your deals, seconds: 2.4 }
    - { text: Out they pop, seconds: 4.5 }
  play: Play
  pause: Pause
  bar: Save an extra 15% with PayPal
  badge_text: 2 deals

facts:
  - { label: My role,  value: Lead UX designer, note: With a design director }
  - { label: When,     value: Jun to Dec 2025,  note: A new idea from leadership }
  - { label: Team,     value: Small and mixed,  note: "Engineering, content, marketing, legal" }
  - { label: Stage,    value: Designed,         note: Nine experiments ready to test }

levels:
  title: It warms up as it gets to know you
  lead: "The widget can't always tell who's there. So the design never pretends."
  start: 1
  items:
    - { name: A stranger,   sure: Less than 70% sure, image: level-0.webp, says: "Unlock your exclusive deals", text: "No name, no guesses. Just a clear reason to log in." }
    - { name: Probably Vikram, sure: 70 to 99% sure,  image: level-1.webp, says: "Vikram, you've got savings", text: "His first name and offers he may like. Skip and Change are one tap away, in case it's wrong." }
    - { name: "It's Vikram", sure: 100% sure,         image: level-2.webp, says: "Morning, Vikram!", text: "Logged in. Straight to his deals, and nothing left to fill in." }

lab:
  title: Make your own Lollipop
  lead: "It gets one thin strip of someone else's page. I tried everything that could make it worth a tap. Now you try."
  tap: Tap the bar to fold it up.
  why: Why it could work
  catch: The catch
  controls:
    - name: Size
      key: size
      options:
        - { label: 56 px, value: s, why: "Slim enough to stay out of the way.", catch: "Easy to miss. Small text is harder to read." }
        - { label: 64 px, value: l, why: "Bigger gets noticed, and it's easier to read.", catch: "It takes more of the shop's screen." }
    - name: Colour
      key: tone
      options:
        - { label: White, value: white, why: "Fits in on almost any shop.", catch: "Fits in so well that people miss it." }
        - { label: Sky,   value: sky,   why: "Blue feels like PayPal, so people trust it.", catch: "The sheet that opens next has to match." }
        - { label: Black, value: black, why: "Nothing stands out more.", catch: "Unless the shop is black too." }
    - name: Badge
      key: badge
      options:
        - { label: Number, value: num, why: "“2 deals” makes people curious.", catch: "It hints, but doesn't say what to do." }
        - { label: Button, value: btn, why: "“Save now” says exactly what to do.", catch: "Looks a little more like an ad." }
        - { label: None,   value: no,  why: "Fewer things to read means a faster choice.", catch: "Less reason to tap." }
    - name: Words
      key: words
      options:
        - { label: The offer,     value: offer, why: "The saving comes first.", catch: "Every ad says that." }
        - { label: Other people,  value: crowd, why: "We trust what other shoppers do.", catch: "It says nothing about this shop." }
    - name: Picture
      key: pic
      options:
        - { label: "Off", value: no,  why: "Feels like a tool, not an ad.", catch: "Nothing to catch the eye." }
        - { label: "On",  value: "yes", why: "A face pulls people in.", catch: "It won't fit when the bar folds up." }
    - name: Movement
      key: move
      options:
        - { label: Still, value: no,   why: "Calm. It never interrupts.", catch: "Easy to scroll past." }
        - { label: Glow,  value: "yes", why: "Our eyes jump to anything that moves.", catch: "Too much of it gets annoying." }
  text: { offer: Save an extra 15% with PayPal, crowd: Join thousands of smart shoppers }

closeup:
  title: Up close
  items:
    - { image: cash.webp,     w: 996, h: 1172, tone: sky,    shape: card,  title: One offer. One number., text: "The saving is the first thing you see.", alt: "Offer card: Get 15% cash back" }
    - { image: detail.webp,   w: 804, h: 1748, tone: navy,   shape: phone, title: "The small print, made human", text: "Three icons, three short lines, one button.", alt: "Offer detail: Earn 5% cash back" }
    - { image: bento.webp,    w: 740, h: 1008, tone: pale,   shape: card,  title: Every offer has a job, text: "Save it, shop it or send it. The button always says which.", alt: "Three offer cards with Save, Shop and Send buttons" }
    - { image: golf.webp,     w: 740, h: 536,  tone: green,  shape: card,  title: Let the product sell, text: "Big photo, one line, one code to copy.", alt: "Offer card: 15% off golf balls" }
    - { image: trending.webp, w: 750, h: 1622, tone: orange, shape: phone, title: At home in any shop, text: "The same small tags work beside someone else's products.", alt: "A shop page with a row of trending products from PayPal" }

hellos:
  title: 36 ways to say hello
  lead: "All approved by legal. The words change with how well PayPal knows you."
  groups:
    - name: A stranger
      items: [Save an extra 15% with PayPal, Claim free 2-day shipping and more, Use PayPal at checkout for an extra 15% off, 15% off when you use PayPal at checkout, "Don't miss out on free 2-day shipping", Exclusive savings with PayPal, Add these savings to your budget, Your deals are ready to redeem, Log in to PayPal to see your exclusive deals]
    - name: Probably Vikram
      items: [Save an extra 15% with PayPal, Claim free 2-day shipping and more, Claim 15% off golf balls with PayPal, Use PayPal at checkout for an extra 15% off, 15% off when you use PayPal at checkout, "Your deals are still available. Don't miss out!", "Don't miss out on free 2-day shipping", Exclusive savings with PayPal, Add these savings to your budget, Your deals are ready to redeem, Log in to PayPal to see your exclusive deals]
    - name: "It's Vikram"
      items: ["Vikram, save an extra 15% with PayPal", "Vikram, claim 15% off golf balls with PayPal", Claim free 2-day shipping and more, "Vikram, use PayPal at checkout for 15% off", 15% off when you use PayPal at checkout, "Don't miss out on 15% off from PayPal", Exclusive savings with PayPal, Add these savings to your budget, Your offers are ready to redeem, Log in to PayPal to see your exclusive deals, "Welcome back! Don't forget your deals.", "Vikram, we saved your deals", "Your offers are still available, Vikram", Your offers are still ready to claim, Remember to check out your deals, Celebrate your birthday with savings]

shop:
  title: Now meet the shop
  lead: "Maya runs a small clothes shop online. She adds Lollipop with one line of code. Pick what's going wrong for her."
  when: When
  show: Show
  gets: What Maya gets
  watch: What she'd watch
  # words = the message on the bar
  cases:
    - { problem: "“They fill the cart, then leave.”", when: "Something is left in the cart", words: "Vikram, we saved your deals", offer: "The deals he already looked at", gets: "A second chance to sell, right when he's about to go.", watch: "Carts that turn into orders" }
    - { problem: "“New people look, but don't buy.”", when: "A first visit, after 8 seconds", words: "Use PayPal at checkout for an extra 15% off", offer: "15% off when they pay with PayPal", gets: "A name people already trust, next to a shop they don't know yet.", watch: "First orders" }
    - { problem: "“They buy once, and that's it.”", when: "Someone comes back", words: "Welcome back! Don't forget your deals.", offer: "Deals that are still open", gets: "A reason to return, without another email.", watch: "Second orders" }
  note: "Maya is made up. Her problems are based on our brainstorm board. Automatic offers were a team idea, drawn here to show how it could work."

bets:
  title: Nine experiments. Which first?
  lead: "The taller the lollipop, the bigger the effect I expect. Tap one."
  high: Big effect
  low: Small effect
  # height is out of 100, read from the ranking I made
  items:
    - { name: Timing,       height: 96, tone: "#0066ff", text: "Wait 8 seconds, or until someone scrolls a third of the page. Let them look around first." }
    - { name: Other people, height: 92, tone: "#ff6a13", text: "“Join thousands of smart shoppers.” We trust what others do." }
    - { name: Open sheet,   height: 76, tone: "#1b2f8f", text: "Open half the sheet right away. Hard to miss, so handle with care." }
    - { name: Badge,        height: 68, tone: "#5fcbff", text: "Swap the number for a button that says what to do." }
    - { name: Colour,       height: 52, tone: "#000000", text: "Sky blue for trust. Black to stand out." }
    - { name: Movement,     height: 48, tone: "#0066ff", text: "A soft glow around the edge, or a turning logo." }
    - { name: Size,         height: 34, tone: "#ff6a13", text: "From 56 to 64 pixels, with bigger text." }
    - { name: Style,        height: 30, tone: "#1b2f8f", text: "Make it look like a tool. People have learned to ignore ads." }
    - { name: Picture,      height: 14, tone: "#5fcbff", text: "Add a small photo of the offer." }

metrics:
  title: "How we'd know it works"
  lead: "One number matters most: people who tap the bar, then buy. Slide to see how each step feeds the next."
  visitors: 10000
  order: 80
  currency: "$"
  steps:
    - { name: See it,       tone: "#b8e8ff" }
    - { name: Tap it,       tone: "#5fcbff", key: tap,   percent: 5,  max: 20, ask: "Of those who see it, how many tap?", lift: "Colour, badge and timing move this one" }
    - { name: Log in,       tone: "#ff6a13", key: login, percent: 40, max: 90, ask: "Of those who tap, how many log in?", lift: "Clear value before the login moves this one" }
    - { name: "Buy with PayPal", tone: "#ffffff", key: buy, percent: 30, max: 90, ask: "Of those who log in, how many buy?", lift: "Offers that fit the person move this one" }
  worth: in orders
  example: "Example numbers, not results. Based on 10,000 shoppers and an $80 order."
  fair: { title: "Would they have bought anyway?", text: "Half the shoppers never see the bar. Only the difference between the two halves counts as a win." }
  stop_title: "When we'd stop"
  stops:
    - { name: People close it right away, text: "It's in the way, not helpful." }
    - { name: The shop gets slower, text: "No deal is worth a slow page." }
    - { name: The shop sells less, text: "Then it's pulling people away from the products." }

limits:
  title: What the build said no to
  lead: "Shops add Lollipop with one line of code. That's its strength, and its limit."
  items:
    - { idea: Save an offer without logging in, answer: "It needs an account to save to. So logging in comes first, and has to feel worth it." }
    - { idea: Jump straight to a product, answer: "Every link would have to be added by hand. So offers cover the whole shop." }
    - { idea: Text the code to a friend, answer: "Not possible yet. It means sharing phone numbers between PayPal and the shop." }

next:
  title: "Everyone should get something"
  items:
    - { who: Shoppers, gets: "Deals that fit, on the page they're already on." }
    - { who: Shops,    gets: "More people who finish buying." }
    - { who: PayPal,   gets: "More reasons to be the button people press." }
  note: "These are the goals. The widget hadn't been measured with real shoppers when I made this, so there are no results to show yet."
---
