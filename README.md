# Family trivia night

A game-show trivia game for the TV and phones. The host screen shows a QR code. Everyone scans it, types a name and answers obscure multiple-choice questions on their phone. A right answer scores 500 points plus up to 500 more for speed.

- **Host:** open the site on the TV or a laptop and choose **Host a game**.
- **Players:** scan the QR code, or open the site and enter the four-letter code.
- **Game controllers:** plug them into the host computer and press any button in the lobby to add a player. B, X, Y and A (or the d-pad) pick the four answers.
- **Pass-and-play:** one device, private timed turns.

Everything is in `index.html`. Phones and the host screen talk through a free public MQTT relay (HiveMQ, with EMQX and Mosquitto as fallbacks) over secure websockets, so no accounts or server are needed. Player names and answers pass through that public relay under a random game code.
