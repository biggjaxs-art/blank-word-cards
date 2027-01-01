# blank-word-cards

A fill-in-the-blank word game for 2 to 4 players. Share the link or the 4-letter code and friends can join without an account.

Everyone writes a word for the same card. Two people matching get 3 points each, three matching get 1 each, all four get none. First to 21 wins.

The whole game is `index.html`. Players' names and answers travel through two free public MQTT relays (EMQX and HiveMQ), so use nicknames.

Includes [MQTT.js](https://github.com/mqttjs/MQTT.js) (MIT licence).
