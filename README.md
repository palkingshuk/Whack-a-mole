# Whack-a-Mole

A browser game made with plain HTML, CSS and JavaScript.

## How to play

1. Click "Start Game".
2. A mole jumps to a random square on a 3 x 3 grid every 0.6 seconds.
3. Click the mole to score 1 point. Each appearance counts only once.
4. The timer counts down from 10. When time is up, an alert shows your final score.

Click "Start Game" again for another round. Clicking it during a round shows an "Error !!" message.

## How to run

```bash
git clone https://github.com/palkingshuk/Whack-a-mole.git
```

Open `Whac-A-Mole/index.html` in a browser.

## Known limitations

- A round lasts about 11 seconds, because the game ends one tick after the timer reaches 0.
- Every click on "Start Game" starts a background timer that is never stopped. In later rounds this can let you start a second game while one is still running. Reload the page to clear it.
- The grid has a fixed width of 606 pixels, so it does not fit small screens.
