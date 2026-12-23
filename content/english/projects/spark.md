---
title: Spark
description: The tool PayPal's support team uses during a call. One screen, the right words, and less explaining twice.
layout: spark
images_folder: images/spark

hero:
  badge: Internal tool, built on Salesforce
  heading: Spark
  text: "One screen for PayPal's support team. It knows who's calling, what went wrong and what to say next."
  play: Play
  pause: Pause
  customer: Grace, on the phone
  say_label: Say this
  # The film plays by itself. "box" is the spot to light up: left, top, width, height in %.
  scenes:
    - { text: "Grace calls. Her details are already open.", seconds: 4.5, image: one.webp, heard: "I can't add my bank.", say: "I can link the bank account for you or I can guide you. What would you prefer?", box: [27.2, 39.9, 46.2, 6.7] }
    - { text: "A quick safety check, on the same screen.", seconds: 4.5, image: two.webp, heard: "Please do it for me.", say: "You agree to receive a text message with a code.", box: [27.2, 54, 44.7, 21.4] }
    - { text: "Checked. On to the bank details.", seconds: 4.5, image: three.webp, heard: "The code is 234413.", say: "Please provide your bank details so I can add your bank account for you.", box: [27.2, 39.9, 46.2, 5.8] }

facts:
  - { label: My part,   value: Led the design,        note: "Discovery to handover, and mentored designers" }
  - { label: Made for,  value: PayPal support team,   note: "They call themselves teammates" }
  - { label: Built on,  value: Salesforce,            note: "A ready-made platform for support teams" }
  - { label: Result,    value: 72 seconds saved,      note: "On an average call" }

again:
  title: "“Can you explain that again?”"
  lead: "Every new person starts from zero. So the customer does too."
  old: Before
  new: With Spark
  said: Times Grace explains
  line: "I tried to add my bank and it didn't work."
  before:
    - { who: First teammate,  back: "Let me pass you to another team." }
    - { who: Second teammate, back: "Sorry, what's the problem?" }
    - { who: A specialist,    back: "Can you tell me from the start?" }
    - { who: "Next day, new call", back: "Hi, how can I help?" }
  after:
    - { who: Any teammate,    back: "I can see your bank was declined. Let's do a quick check and try again." }
  note: "A typical call, written for this page."

old:
  title: The old tool had answers. Good luck finding them.
  lead: "We sat with the team every week and watched them work. Tap a number."
  items:
    - { name: One line for every call,  text: "The same opening question, whoever is calling and whatever went wrong. After that, you're on your own." }
    - { name: Seven tabs,               text: "The answer is in one of them. The customer hears you clicking." }
    - { name: A warning with no reason, text: "Something is wrong with this account. It doesn't say what, or what to do." }
    - { name: A menu to memorise,       text: "Eight topics, each with more inside. New people had to learn where everything lives." }
    - { name: Waiting,                  text: "Pages took seconds to load. Many times a call, that adds up." }
  note: "Redrawn with made-up details, because the real screens show real customers."

why:
  title: "Why Salesforce?"
  lead: "Calls kept growing and the old tool couldn't keep up. There were three ways to go."
  routes:
    - { name: Fix the old tool,      good: "Nobody has to learn anything new", bad: "Slow underneath. New paint wouldn't help.", pick: false }
    - { name: Start from nothing,    good: "Total freedom",                    bad: "Years spent on basics like cases, logins and search.", pick: false }
    - { name: Build on Salesforce,   good: "The basics are done. We spend our time on the call itself.", bad: "Its rules limit the design.", pick: true }
  price: "The price we paid"
  price_text: "Salesforce has its own way of doing things, and some of it got in the way. I made the case for putting the teammate's experience first. Everyone agreed, so where the standard parts didn't fit, we designed our own."

screen:
  title: Rented walls, our own furniture
  lead: "See which parts came with Salesforce, and what each part we designed is for."
  image: one.webp
  # boxes are left, top, width, height in %
  parts:
    - { name: From Salesforce, head: "Cases, tabs and search", text: "Keeps several customers open at once, and every case on record. We didn't need to invent this.", boxes: [[0, 9.2, 100, 14.8]] }
    - { name: Who's calling,   head: "Everything about Grace", text: "Checked or not, money she can use, money on hold, and any limits. No more asking.", boxes: [[0.6, 25, 24.4, 74.6]] }
    - { name: What to do,      head: "One step at a time", text: "What she wants, what we found, how it ends. The words to say sit at the top.", boxes: [[25.6, 25, 49.4, 74.6]] }
    - { name: Where to look,   head: "Answers that follow the call", text: "Pick “Add bank” and the right articles are waiting. No searching.", boxes: [[75.6, 25, 23.8, 74.6]] }

talk:
  title: The new thing is the words
  lead: "The old tool had one line for every call. Spark has one for every situation. Adding a bank can go wrong in seven ways. Pick one."
  knows: Spark sees
  say: Say this
  do: Then
  cases:
    - { name: Safety check failed,        knows: "Declined for risk. A code by text can clear it.",   say: "Your bank was stopped by a safety check. I'll text you a code, then we'll try again together.", do: "Send the code, then retry on the call" }
    - { name: Account has a limit,        knows: "A limit on the account, with its date and reason.",  say: "There's a limit on your account. Here's what will lift it.", do: "Lift it, or pass it to a specialist with the notes" }
    - { name: Linked to another account,  knows: "This bank already belongs to a different account.",  say: "This bank is linked to another PayPal account. Could it be an old one of yours?", do: "Find the account and sort it out there" }
    - { name: Bank we can't accept,       knows: "The bank is on the not-accepted list.",              say: "We can't add this bank, and it's nothing you did. Do you have another one we could use?", do: "Add a different bank" }
    - { name: Bank was disabled,          knows: "PayPal disabled it, and when.",                      say: "This bank was switched off. A quick check and I can turn it back on.", do: "Check it's Grace, then switch it on" }
    - { name: Bank was removed,           knows: "It was on the account before.",                      say: "You've used this bank before. I can bring it back after a quick check.", do: "Check it's Grace, then bring it back" }
    - { name: The bank said no,           knows: "The refusal came from the bank, not PayPal.",        say: "Your bank turned this down. They can tell you why, and I'll note it here so you won't have to explain again.", do: "Note it on the case" }
  rules:
    - { name: Sound like a person, text: "It should be easy to say out loud." }
    - { name: One thing at a time, text: "One line, then one step." }
    - { name: "A guide, not a script", text: "Teammates can say it their own way." }
  note: "The seven reasons come from our map of the “add bank” flow. I wrote the lines here as examples."

versions:
  title: Four tries at one list
  lead: "All we had to show was a customer's banks and cards. It took four rounds."
  items:
    - { name: A table,         image: v1.webp, w: 798, h: 654, text: "Quick to scan. But every bank looked the same, and it's easy to pick the wrong row on a live call." }
    - { name: A wall of cards, image: v2.webp, w: 944, h: 819, text: "Easy to recognise. But no status, and you had to scroll sideways to see them all." }
    - { name: List and card,   image: v3.webp, w: 909, h: 818, text: "Problems show in the list, details open beside it. Much better, but it still didn't say what to do." }
    - { name: The final one,   image: v4.webp, w: 984, h: 885, text: "The same list, with the words to say and the next step on top.", last: true }

results:
  title: What changed
  big: 72 seconds
  big_text: saved on an average call
  sum: "That's two hours back for every 100 calls."
  items:
    - { number: 4.1 / 5, text: How happy teammates were with Spark }
    - { number: Down 2.4%, text: Customers calling back about the same thing }
    - { number: Up 10%,  text: Teammates who could help with Spark and wanted to use it again }
  note: "Approximate. January to March 2023, for the first four call reasons, in a few countries."

hurdles:
  title: What nearly stopped us
  items:
    - { name: "There were no numbers", text: "The old tool tracked nothing, so nobody could say if a new one was better.", fix: "I asked for the same tracking in both tools, and listed nine things to compare. Until the numbers came, we learned by watching and talking to teammates." }
    - { name: "The team kept changing", text: "Product and design people left, and their decisions left with them.", fix: "I set up one clear process and wrote everything down, so new people could pick it up." }
    - { name: "“Salesforce can't do that”", text: "Many good ideas hit a technical wall.", fix: "We agreed early that the experience came first. That made it easier to ask for custom parts." }

next:
  title: Where it could go
  items:
    - { name: Learn it faster,   text: "Teach new teammates inside the tool, so training takes less time." }
    - { name: Hear the mood,     text: "Notice when a customer is upset, and suggest a kinder line." }
    - { name: Talk to other tools, text: "Share what Spark knows, so fewer things are typed twice." }
  note: "Ideas for later. These weren't built."
---
