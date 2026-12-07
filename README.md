# VA Line

A practice game for learning virtual assistant skills. Clients bring a problem, you pick how to handle it, and the game shows how each choice would land, from best to worst.

## How it plays

- Pick a line (Customer Support, Medical Admin, Executive Assistant, E-commerce, Admin) and a client.
- Read the scene, choose one of four answers, then see the feedback and the tip.
- Earn XP, stars and a streak. Ranks unlock harder clients (Level 1 to Level 4).
- Daily, weekly and monthly goals come from short "daily check" tasks.

## Run it

The game is one static file: `public/index.html`. Open it in a browser, or host the `public` folder on any static host. No build step, no dependencies.

- **Cloudflare:** `wrangler.jsonc` is already set up. Import this repo in Workers & Pages and keep the default deploy command (`npx wrangler deploy`).
- **Netlify, Vercel, GitHub Pages:** leave the build command empty and set the publish directory to `public`.

Progress is saved in the browser (localStorage), so it stays on the device and browser where you played.

## Note

All clients, policies and scenes are made up for practice. In a real job, the client's own rules always come first.

## License

MIT License, see the LICENSE file.

The pictures (`public/avatar.webp` and the `public/art/` folder) are not covered by the MIT License.
