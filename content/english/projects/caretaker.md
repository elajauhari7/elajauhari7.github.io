---
title: Caretaker
description: A home's solar breaks. Caretaker finds it, plans the trip, checks the repair and claims the money back.
layout: caretaker

# Photos: static/images/caretaker/. The map: air0 to air4.webp, from far away to close up. The phone screen: layouts/partials/caretaker-screens.html
hero:
  badge: AI agents that look after equipment
  heading: Caretaker
  tag: No power
  tag_text: 1 of 2,400 homes
  text: "A home's solar breaks. Caretaker finds it, plans the trip, checks the repair and claims the money back."
  role: "My role: design, build, pitch and improve"
  web: "Web app, for the office"
  phone: "Phone, for the technician"

why:
  title: When equipment stops, money stops.
  big: $10 billion
  text: "That's how much large solar sites worldwide may have lost in 2024, because equipment didn't work as it should."
  source: Raptor Maps, 2025 report
  link: "https://raptormaps.com/resources/2025-global-solar-report"
  photos:
    - { src: turbine, alt: "A wind turbine with its blades torn apart" }
    - { src: burn, alt: "A hole burned through a solar panel" }
    - { src: crack, alt: "A solar panel with shattered glass" }
  save_title: What Caretaker saves on one repair
  save:
    - { big: 25 days, text: of power the home would have lost }
    - { big: 1 trip,  text: "because the right part is on the van" }
    - { big: The part, text: "because the maker pays, not the company" }
  note: "An example repair. The next section shows how it adds up."

impact:
  title: Same broken solar. 25 fewer days without power.
  days: 31
  off: Day without power
  on: Day with power
  rows:
    - name: Today
      dark: 30
      number: 30
      unit: days without power
      marks:
        - { day: 21, text: The owner sees a high bill, left: true }
        - { day: 24, text: "First visit, no part", trip: true }
        - { day: 31, text: "Second visit, fixed", trip: true }
      facts: [["2", trips], ["900", kWh lost], ["The company", pays for the part]]
    - name: With Caretaker
      good: true
      dark: 5
      number: 5
      unit: days without power
      marks:
        - { day: 3, text: Caretaker sees it }
        - { day: 6, text: "One visit, fixed", trip: true }
      facts: [["1", trip], ["150", kWh lost], ["The maker", pays for the part]]
  note: "An example, not a measured result: one home that makes 30 kWh of power a day."

agents:
  title: Five small agents. One plan.
  items:
    - { name: Health,   text: Sees what stopped working,  photo: house,      alt: A house with solar panels on the roof }
    - { name: Planning, text: Turns four jobs into one trip, photo: technician, alt: A technician carrying a solar panel on a roof }
    - { name: Parts,    text: Gets the part on the van,   photo: label,      alt: A solar inverter on a wall }
    - { name: Photos,   text: Checks the work on site,    photo: crack,      alt: A solar panel with shattered glass }
    - { name: Money,    text: Claims the cost back,       photo: maker,      alt: The maker's name on a solar inverter }
  sum: { name: Caretaker, text: "One for every site. It puts their work together and asks a person to say yes." }

walk:
  title: Watch one repair
  web: "Web app: Priya, in the office"
  phone: "Phone: Marco, on the roof"
  steps:
    - { agent: Health,    when: "Monday, 6 am",  title: It sees the power stop,         text: "2,400 homes are checked every morning. This one has made nothing since Saturday, and the owner hasn't noticed." }
    - { agent: Planning,  when: "Monday, 7:30 am", title: Four jobs become one trip,    text: "Three homes nearby are due a yearly check. They join the repair on Thursday, and Priya approves it." }
    - { agent: Parts,     when: "Thursday, 8 am", title: The right part gets on the van, text: "The new inverter was in the depot. Now it's on its way with Marco." }
    - { agent: Photos,    when: "Thursday, 10 am", title: The phone checks the work,    text: "Marco takes photos. The phone spots a cracked panel nobody had reported.", phone: true }
    - { agent: Money,     when: "Thursday, 11 am", title: The maker gets the bill,      text: "The part was under warranty. The claim is ready, and Priya sends it." }
    - { agent: Caretaker, when: "Thursday night", title: Back to green,                 text: "The home makes power again, and Caretaker remembers what fixed it." }

sync:
  title: Marco only takes photos
  lead: "His phone checks each one and fills in the web app. Nobody types."
  term: "This is called computer vision: software that can tell what's in a picture."
  play: Play
  pause: Pause
  shots: [[Too blurry, "It asks Marco to take the photo again"], [Label read, "The serial number is saved for him"], [Crack found, "A new repair is added to the list"]]

scale:
  title: Now do that for 2,400 homes
  lead: "An example week for Priya. Every square is a home."
  total: 2400
  counts:
    - { n: 22, text: repairs joined to a planned trip }
    - { n: 9,  text: parts moved before the visit }
    - { n: 58, text: serial numbers read from photos }
    - { n: 6,  text: claims written }

control:
  title: People keep the last word
  items:
    - { name: It does it,      items: [Reads a serial number, Asks for a better photo, Updates the site's health] }
    - { name: Priya taps yes,  items: [Approves a trip, Moves a part, Adds a repair] }
    - { name: Only a person,   items: [Is it safe to switch on?, Repair or replace?, Sends the claim] }

sites:
  title: Not only solar
  items:
    - { src: turbine,  alt: "A wind turbine with its blades torn apart", name: Wind turbines }
    - { src: plug,     alt: "A charging cable plugged into a street charger", name: Car chargers }
    - { src: antennas, alt: "Antennas at the top of a mobile phone tower", name: Mobile towers }

role:
  title: My role, end to end
  lead: "I take Caretaker from idea to customer, and back again."
  loop: "I repeat pitch and improve with customers"
  steps:
    - { name: Design,  text: "The five agents, the web app and the phone screens. I also decide what needs a person's yes." }
    - { name: Build,   text: "I build with AI, so there's a working agent to try, not just pictures of one." }
    - { name: Pitch,   text: "I present it to customers and show them how it works." }
    - { name: Improve, text: "I listen to their feedback, make the agent better and show it again." }

credits:
  title: Photo credits
  note: "The photos and the map are real. The homes, names and numbers are examples. Photos are from Wikimedia Commons, cropped, and one copy is blurred on purpose. The aerial photos are darkened."
  items:
    - { what: Cracked panel, by: ArnoldReinhold, licence: CC BY-SA 4.0, link: "https://commons.wikimedia.org/wiki/File:Solar_panel_damaged_NNHS.agr.jpg", terms: "https://creativecommons.org/licenses/by-sa/4.0/" }
    - { what: Inverter, by: David Hawgood, licence: CC BY-SA 2.0, link: "https://commons.wikimedia.org/wiki/File:Installation_of_solar_PV_panels_-_inverter_-_geograph.org.uk_-_2624304.jpg", terms: "https://creativecommons.org/licenses/by-sa/2.0/" }
    - { what: House, by: David Hawgood, licence: CC BY-SA 2.0, link: "https://commons.wikimedia.org/wiki/File:Installation_of_solar_PV_panels_-_job_done_-_geograph.org.uk_-_2624280.jpg", terms: "https://creativecommons.org/licenses/by-sa/2.0/" }
    - { what: Technician, by: Stephen Yang / The Solutions Project, licence: Public domain, link: "https://commons.wikimedia.org/wiki/File:Technicians_working_on_a_solar_panel_installation_(9235).jpg" }
    - { what: Burned panel, by: BFV Radkersburg, licence: CC BY-SA 2.0, link: "https://commons.wikimedia.org/wiki/File:ABI_Konrad_PV_Seibersdorf_4_(54373846232).jpg", terms: "https://creativecommons.org/licenses/by-sa/2.0/" }
    - { what: Wind turbine, by: Dietmar Händel, licence: CC BY 2.0, link: "https://commons.wikimedia.org/wiki/File:Kaputtes_Windrad_bei_M%C3%BCnchberg_20170304_DSC_7928.jpg", terms: "https://creativecommons.org/licenses/by/2.0/" }
    - { what: Car charger, by: Ivan Radic, licence: CC BY 2.0, link: "https://commons.wikimedia.org/wiki/File:Close-up_of_an_electric_car_charging_station_with_a_car_plugged_in.jpg", terms: "https://creativecommons.org/licenses/by/2.0/" }
    - { what: Mobile tower, by: J.smith, licence: CC BY-SA 2.5, link: "https://commons.wikimedia.org/wiki/File:Cell-Tower.jpg", terms: "https://creativecommons.org/licenses/by-sa/2.5/" }
    - { what: Aerial photos, by: US Geological Survey, licence: public domain, link: "https://imagery.nationalmap.gov/arcgis/rest/services/USGSNAIPPlus/ImageServer" }
    - { what: Driving route, by: OpenStreetMap contributors, licence: ODbL, link: "https://www.openstreetmap.org/copyright" }
---
