# Campus Loop — Swiggy MCP prototype

A Swiggy-inspired, rules-based prototype for a student tiffin pack. It deliberately uses **no AI model and no API key**. The recommendation copy is produced by simple, inspectable rules in `public/app.js`.

## Run locally

1. Install Node.js 18 or newer.
2. Open this folder in VS Code.
3. In VS Code's terminal, run `npm start`.
4. Visit [http://localhost:3000](http://localhost:3000).
5. Click **Connect Swiggy MCP** and complete Swiggy's phone/OTP flow. This is OAuth with PKCE; no API key is used or stored in the project.

Once connected, **Search live Food** calls the Food MCP server (`get_addresses` then `search_restaurants`). **Load real Dineout picks** calls Dineout MCP (`search_restaurants_dineout`) using Indore coordinates. The in-app weekly credits, personalisation, provider forecast, and reward tier are intentionally shown as `Simulated app layer` because they are the proposed Campus Loop product, not Swiggy MCP tools.

## Demo flow

1. Connect Swiggy MCP (show the success state).
2. Choose one of three campus meals — generated with visible rules, not an LLM.
3. Confirm it and show the credit held at checkout.
4. Open the provider forecast to show tomorrow's known demand.
5. Complete the six-credit progress path and open the Sunday Dineout card.
6. Load real Dineout results if connected.

## Deployment

For the case-competition recording, use localhost. Swiggy's OAuth documentation permits `http://localhost` for development. A public deployment needs an exact HTTPS callback URL. Set `APP_URL` to the public root URL, deploy this Node app to any Node host, and ensure that exact callback `${APP_URL}/auth/swiggy/callback` is registered/allowed by Swiggy before trying to sign in.

Do not deploy tokens or put them in source control. This prototype keeps tokens only in server memory, so sign-in resets when the server restarts.

## Honest prototype boundary

- **Real after sign-in:** OAuth, Food restaurant discovery, Dineout restaurant discovery.
- **Simulated on purpose:** Campus Loop credits, personalised ranking rules, provider allocation/headcount, fixed delivery windows, completion tier, Sunday reward eligibility.
- **Not included:** cart, checkout, payment, order placement, or table booking. They make external state changes and are unnecessary for this demonstration.

## Swiggy MCP evidence

- [Developer quickstart](https://mcp.swiggy.com/builders/docs/start/developer/)
- [OAuth / PKCE guide](https://mcp.swiggy.com/builders/docs/start/authenticate/)
- [Food ordering tool journey](https://mcp.swiggy.com/builders/docs/build/recipes/order-food/)
- [Dineout discovery tool journey](https://mcp.swiggy.com/builders/docs/build/recipes/book-a-table/)
