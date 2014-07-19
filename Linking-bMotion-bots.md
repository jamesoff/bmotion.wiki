bMotion bots can be linked together to allow them to interact.

## Setup 
* Install and configure bMotion on each bot
* Make sure all bots are on the botnet together. For best results, they should be sharing userfiles (so they all sync IRL and GENDER settings)
* bMotion should discover other bMotion bots on the botnet automatically.

## Test

In a channel where bMotion is condifured active on all bots, try:

`.bmotion BOT parse %BOT[hello]`

A different bot than BOT should respond:

    [  JamesOff] .bmotion NoTopic parse %BOT[hello]
    [@MonicaOff] hello
    [  JamesOff] .bmotion MonicaOff parse %BOT[hello]
    [@  NoTopic] Hello.

Note that the selection of bot by the code is random so there is no reliable way to test every combination of bots if you have more than a couple of them.