---
title: "Dispute filing experience"
description: "How I led the redesign of PayPal's dispute filing, from first research to release."
images_folder: images/disputes
hero:
  heading: Dispute filing experience
  text: A dispute is how you ask PayPal for help when a payment goes wrong. It took 11 minutes, and most people picked the wrong option. I led the redesign, from the first interview to release.
  image: after-choose.webp
  alt: "New first screen. It says: Tell us what's wrong so we can help you fix it."
facts:
  - { label: My role,  value: Lead UX designer, note: Led a team of 2 designers }
  - { label: When,     value: Jun to Dec 2025,  note: First release shipped }
  - { label: Team,     value: "Product, content, legal", note: Plus 2 engineering teams and design leadership }
  - { label: Result,   value: 10% more people finished, note: "In a product used by 434M+ people" }

sections:
  - type: text
    theme: white
    title: A long form at a stressful moment
    lead: People came here worried about their money. The form was built around how PayPal works, not how people think.
    stats:
      - { big: 96%,    text: were filing for the first time }
      - { big: 11 min, text: average time to finish }
      - { big: 62%,    text: picked the wrong type of problem }

  - type: steps
    theme: black
    title: From tangled to clear
    lead: How I worked, one dot at a time.
    items:
      - { icon: search,  title: Spot,     text: Went through the live form and marked every problem. }
      - { icon: chat,    title: Listen,   text: Heard from buyers and sellers where they struggled. }
      - { icon: headset, title: Watch,    text: Joined live calls with support agents. }
      - { icon: route,   title: Untangle, text: Turned one messy path into two clear ones. }
      - { icon: pen,     title: Design,   text: Made new screens for buyers and sellers. }
      - { icon: flag,    title: Release,  text: "Got legal, product and engineering on board." }

  - type: research
    theme: blue
    title: Four ways to find the real problem
    lead: 100 people took part. I also listened in on live support calls.
    items:
      - { icon: search, big: 8 steps,      title: Expert review,     text: I checked each screen against known good practice. It turned up 9 critical issues. }
      - { icon: target, big: 60 sessions,  title: Usability testing, text: "We watched people try to file a dispute, in guided remote sessions." }
      - { icon: chat,   big: 40 interviews, title: In-depth interviews, text: "Longer conversations with buyers and sellers about what went wrong." }
      - { icon: eye,    big: 32 hours,     title: Watching support calls, text: "4 one-hour sessions a week, for 8 weeks, with the agents who solve disputes." }
    people_title: Who took part
    people:
      - { group: Buyers,  a: New to PayPal,  ap: 70, b: Existing customers, bp: 30 }
      - { group: Sellers, a: Small and medium, ap: 60, b: Large, bp: 40 }

  - type: flow
    theme: white
    title: What the old form put people through
    lead: Eight screens, but really just three jobs. Each one was harder than it should have been.
    groups:
      - title: Say what went wrong
        count: 4 screens
        text: The same thing, asked four different ways.
        screens:
          - { image: old-1.webp, text: Pick from 12 reasons }
          - { image: old-2.webp, text: Type in the item again }
          - { image: old-3.webp, text: Pick a reason again }
          - { image: old-4.webp, text: Explain it once more }
      - title: Prove it
        count: 2 screens
        text: Lots of questions, very little help.
        screens:
          - { image: old-5.webp, text: Answer 4 questions at once }
          - { image: old-6.webp, text: "Add documents, but which?" }
      - title: Send it
        count: 2 screens
        text: Then wonder what happens next.
        screens:
          - { image: old-7.webp, text: Check everything }
          - { image: old-8.webp, text: "Was a case opened, or not?" }

  - type: findings
    theme: grey
    title: Where people got stuck
    lead: Tap a number to see the problem on the screen.
    # spot = where the highlight starts and how tall it is, in % of the screen
    items:
      - image: stuck-1.webp
        alt: "Old first screen with reasons in groups"
        title: Choosing a reason
        points:
          - { spot: [37, 57.5],   pin: 41,   label: Too many choices,    text: "12 options in 4 groups, in PayPal's own terms." }
          - { spot: [70, 24.5],   pin: 73.5, label: Groups that overlap, text: "Is it the purchase, or the seller?" }
          - { spot: [86.5, 7.5],  pin: 90.5, label: Wrong place,         text: This only makes sense once a dispute is open. }
      - image: stuck-3.webp
        alt: "Old third screen with 7 choices"
        title: Telling us more
        points:
          - { spot: [24.5, 9.5], pin: 28.5, label: No memory,           text: People had already answered this in step 1. }
          - { spot: [34.5, 6.5], pin: 37.7, label: Two problems in one, text: "\"Hasn't reached me\" and \"I refused delivery\" are opposites." }
          - { spot: [34.5, 46.5], pin: 60,  label: No help,             text: "7 options with no examples. 62% picked the wrong one." }
      - image: stuck-5.webp
        alt: "Old fifth screen with 4 questions about contacting the seller"
        title: Contacting the seller
        points:
          - { spot: [5, 6],       pin: 7.8,  label: Three words for one thing, text: "The form says \"problem\", \"issue\" and \"case\", and means the same thing." }
          - { spot: [19.5, 4],  pin: 21.7, label: No way to save,          text: "Close it halfway, and you start again." }
          - { spot: [39.5, 59], pin: 43,   label: Four questions at once,    text: The most demanding screen of all. }

  - type: board
    theme: white
    title: My notes from the review
    lead: Point at any sticky note to read it. On a phone, tap it. Scroll sideways to see all 8 screens.
    image: audit.webp
    alt: Review board showing each old screen with sticky notes beside it
    width: 2700
    notes:
      - { color: orange, style: "left:0.49%;top:13.45%;width:3.82%;height:13.56%", title: "Step 1: reasons", text: "Can these options be clearer and easier to relate to?" }
      - { color: orange, style: "left:0.49%;top:27.68%;width:3.82%;height:13.56%", title: "Step 1: reasons", text: "Why is refund its own option? A refund already comes with \"not received\" and \"not as described\"." }
      - { color: orange, style: "left:0.49%;top:41.92%;width:3.82%;height:13.56%", title: "Step 1: reasons", text: "Our research also says these options aren't clear, and they mislead people." }
      - { color: orange, style: "left:0.49%;top:56.16%;width:3.82%;height:13.56%", title: "Step 1: reasons", text: "Same question here. Can these options be clearer and easier to relate to?" }
      - { color: orange, style: "left:11.11%;top:12.77%;width:3.82%;height:47.46%", title: "Step 1: issues with the seller", text: "\"I wasn't satisfied with the seller's offer\" belongs after filing, not here. Are bad reviews really something to report? And is \"product not listed\" needed at all? Each group needs a clear purpose." }
      - { color: green, style: "left:11.11%;top:61.36%;width:6.62%;height:14.92%", title: "Questions for the team", text: "Can we change all of these options? Which special cases do we need to cover? Will the other areas this touches be part of our scope and timeline?" }
      - { color: green, style: "left:11.11%;top:77.40%;width:6.62%;height:13.56%", title: "Questions for the team", text: "Could one screen before this ask if it's about a product or a service? Then we could show more specific options." }
      - { color: orange, style: "left:18.76%;top:24.29%;width:2.18%;height:7.74%", title: "Step 2: item details", text: "Why do we ask for the product name and type? People just came from that exact payment." }
      - { color: orange, style: "left:27.72%;top:39.55%;width:3.79%;height:12.94%", title: "Step 2: item details", text: "We ask for the item type here, then ask again on later screens. Ask once, then only ask what's still missing." }
      - { color: orange, style: "left:27.04%;top:62.49%;width:2.18%;height:15.31%", title: "Step 2: examples", text: "These examples repeat the same information and don't help. Improve them, or show them as pictures. The question may be simple enough without them." }
      - { color: orange, style: "left:28.98%;top:8.64%;width:3.79%;height:7.74%", title: "Every step", text: "The words keep changing: problem, issue, case. Pick one and introduce it properly." }
      - { color: orange, style: "left:28.98%;top:16.84%;width:3.79%;height:7.74%", title: "Step 3: tell us more", text: "\"Hasn't reached me\" and \"I refused delivery\" are different problems. Should refused delivery sit somewhere else?" }
      - { color: orange, style: "left:39.36%;top:13.11%;width:3.79%;height:26.38%", title: "Step 3: tell us more", text: "What people picked in step 1 isn't carried over. One option mixes two problems. \"I haven't received the tracking info\" could just say \"I need tracking info\". Wrong address should be a main reason. Fix: remember answers and split the mixed option." }
      - { color: orange, style: "left:52.58%;top:10.96%;width:3.79%;height:24.80%", title: "Step 4: other details", text: "\"Scheduled to be delivered\" doesn't fit services. \"Refund amount\" assumes people don't want the item any more. With several items, how do they pick the right one? Let them see the invoice, and mark what's required." }
      - { color: orange, style: "left:65.33%;top:19.72%;width:2.18%;height:12.15%", title: "Step 5: seller contact", text: "The line under the heading doesn't match the options below it. Make them agree." }
      - { color: orange, style: "left:77.88%;top:20.00%;width:2.18%;height:8.53%", title: "Step 6: add documents", text: "This step can't be skipped, so we must say which documents we mean. The info icon should also sit closer to the document." }
      - { color: orange, style: "left:96.02%;top:11.13%;width:2.18%;height:18.08%", title: "Step 8: confirmation", text: "We said \"case\" one screen ago. Now it says \"message sent to seller\", and the button says \"case details\". Was a case opened or not? Too many messages at once." }
      - { color: orange, style: "left:96.02%;top:29.77%;width:2.18%;height:7.74%", title: "Step 8: confirmation", text: "\"View case details\" is fine as the main button. Do we need a second one?" }
      - { color: green, style: "left:96.02%;top:38.25%;width:3.54%;height:7.23%", title: "Questions for the team", text: "Is there a policy reason for using this message?" }

  - type: voices
    theme: grey
    title: What people told us
    items:
      - who: Buyers
        quote: I just wanted to know if my package was coming. I didn't want to file a case, I just wanted an answer.
        text: Many people filed for orders that were still on the way. Nobody had shown them where the order was.
      - who: Small and medium sellers
        quote: I don't always know what the buyer selected, half the time it doesn't match what they actually message me about.
        text: They run the business alone and needed clear guidance at every step.
      - who: Large sellers
        quote: Our support team handles most of these directly, by the time the platform gets involved, we've already resolved it.
        text: They already had help teams. Going through PayPal only slowed things down.

  - type: text
    theme: white
    title: What the support calls showed me
    stats:
      - { big: 60 to 70%, text: of disputes could have been solved before filing, with clearer order information }
      - { big: 1 process, text: "for everything, from a ₹500 order to a ₹5 lakh claim" }
      - { big: 0 context, text: "The system didn't say what kind of seller it was, so agents worked it out by hand" }

  - type: insight
    theme: black
    text: This wasn't a form problem. It was a system problem.
    note: We were using one tool for every problem, even when a dispute wasn't the right answer.

  - type: paths
    theme: white
    title: One form became two paths
    items:
      - title: Large sellers
        text: Buyers see the seller's message and contact details first. PayPal steps in only if that doesn't work.
        image: after-seller.webp
        alt: Screen suggesting the buyer contact the seller directly
      - title: Everyone else
        text: A shorter, guided dispute in plain words. About 98% of people still need this path, so most of the work went here.
        image: after-one.webp
        alt: "Screen asking: What's the issue with your purchase?"

  - type: board
    theme: grey
    title: Mapping every route
    lead: Before drawing screens, I mapped each way in, each way out and each question we still had to answer. Scroll sideways to see it all.
    image: map.webp
    alt: Flow map with every route a buyer can take to report a problem
    width: 2400

  - type: decisions
    theme: white
    title: Five changes that mattered most
    items:
      - title: Ask in plain words
        before: 12 options written in PayPal's own terms.
        after: "The 3 most common problems, in words people use. Everything else sits under \"Something else?\""
        why: Three problem types made up most disputes, so we put those first.
        image: after-choose.webp
        before_image: old-1.webp
      - title: Show the order first
        before: People couldn't see where their order was, so they filed too early.
        after: "Order status, delivery date and tracking come first. You can still report the problem."
        why: If people get their answer here, they may not need a dispute at all.
        image: after-order.webp
      - title: One decision at a time
        before: 4 questions on one screen, and no way to save.
        after: "One question per screen. Answers carry forward, and \"Save for later\" is always there."
        why: People are stressed. Small steps are easier to finish.
        image: after-one.webp
        before_image: old-5.webp
      - title: Say what proof helps
        before: One upload box with no guidance.
        after: "Clear slots with examples, such as an invoice or a chat with the seller."
        why: Better proof at the start means less back and forth later.
        image: after-proof.webp
      - title: Show what happens next
        before: "\"Message sent\" or \"case opened\"? People couldn't tell, and saw no dates."
        after: "A simple timeline with dates, and the same words all the way through."
        why: Knowing what comes next builds trust.
        image: after-next.webp

  - type: wide
    theme: grey
    title: The seller's side
    lead: Contacting the seller only works if sellers are ready for it. So I designed a tool where they write a message, add their contact details and see exactly what buyers will see. I covered the error screens too.
    image: seller-tool.webp
    alt: Seller tool with a preview of the message that buyers will see

  - type: tradeoffs
    theme: white
    title: What I had to give up, and why
    lead: The best design on paper isn't always the one you can ship.
    items:
      - { who: Legal,       limit: Every word had to hold up legally., choice: I wrote the text together with the legal team so it stayed safe and simple. }
      - { who: Product,     limit: Everyone had a different view of the top options., choice: "We shipped the 3 most used and grouped the rest." }
      - { who: Legal,       limit: Possible fraud can never go to the seller first., choice: "Those reports now go straight to PayPal's fraud team." }
      - { who: Engineering, limit: Automatic sorting by AI wasn't ready., choice: "We launched with simple rules that worked from day one." }
      - { who: Sellers,     limit: They wanted proof before the conversation starts., choice: "We made the upload required on that path, and explained what to add." }
      - { who: Legal,       limit: "We couldn't show how often sellers fix things, as it might put people off filing.", choice: We took that message out of the first release. }

  - type: results
    theme: blue
    title: What changed
    stats:
      - { big: 11 to 6 min, text: average time to file }
      - { big: 8 to 5, text: "steps to file, and sometimes just 4" }
      - { big: "+10%",      text: more people finished }
    note: These numbers are directional. They come from the product review, support data and expected changes in behaviour.

  - type: learned
    theme: white
    title: What I took away
    items:
      - { title: Not every problem needs the same fix, text: Splitting people into two paths did more than polishing one form. }
      - { title: Help starts before the form, text: The biggest gain came from giving people answers earlier. }
      - { title: Clear words cut support calls, text: "When people know what to do and what happens next, they need less help." }
      - { title: Limits shape good design, text: Working with legal and engineering early is what got this shipped. }
---
