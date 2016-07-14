# Pipeline
When the user enters the chatroom, there should be some sort of greeter. (`Hello There! How can I help you?`) All response should be piped to Relobot, the "load balancer" that passes the conversation onto other bots.

# Relobot Details:
Tasks: Figure out what the User wants.
Intents:
- RedirectTransportation
- RedirectLodging
- WhatIsLeap
- WhereIsLeap

When any of these Intents are triggered, they should pass the task onto the corresponding bot.
It can also answer hard coded questions as well. (`How much does LEAP pay?`)

# TransportationBot
Tasks: Help the user figure out what the traffic situation is like
Intents:
Workflow: 

# LodgingBot
Tasks: Help the user narrow down the search for a temporary lodging location.
Intents:
Workflow:
- Ask about rent price range.
- Ask about location range.
- Ask about commute options.