# drift

drift generates a whole low-poly planet from a seed and runs it in the browser. One HTML file, one CDN script (Three.js), no build step.

- **Seeded worlds.** Noise seeded from one number builds the planet and its clouds. Press `N` or "new world" for a new seed.
- **Momentum drag.** Drag to orbit; release and the planet keeps spinning with inertia.
- **Click to shoot.** Clicks launch meteors that streak across the sky.
- **Day and night.** Clouds, shooting stars and a day/night cycle run continuously.
- **Speed control.** `[` and `]` slow down and speed up time.

## Run it

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

## License

MIT. See [LICENSE](LICENSE).
