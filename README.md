# One Good Action

**One small action per day. No account, no tracking.**

A minimal web page that suggests **one good action** per day—something small you can do to make the world a bit better. Same date = same suggestion everywhere, so you can share “today’s action” with others.

## Why this idea

- **Small steps compound.** One kind act or one moment of attention doesn’t fix everything, but it changes the tone of a day—for you and for others.
- **No sign-up, no data.** Open the page, get an idea, close it. No analytics, no accounts.
- **Open list.** The list of actions lives in `actions.js`. You can add your own, translate, or fork and adapt.
- **One per day.** The same calendar day gives the same action for everyone (seeded by date), so it’s easy to say: “Today’s action is: …”

## How to use

1. Open `index.html` in a browser (or host it anywhere static).
2. You see today’s action. Do it if you can.
3. “Another idea” gives a random action from the list.

## Run locally

```bash
# Python
python -m http.server 8080
# then open http://localhost:8080

# or just open index.html in a browser
```

## Add your own actions

Edit `actions.js`: add strings to the `ACTIONS` array. Keep them short, concrete, and doable in a few minutes.

## License

MIT. Use it, change it, spread it.

---

*If everyone did one good action a day, the world would already be different.*
