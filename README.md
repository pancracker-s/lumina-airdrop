# Lumina Network — Claim Portal

Official token claim page for the $LUM Season 1 airdrop.

Static site — enable GitHub Pages on the `main` branch (root) and it goes live.

## Customization

All operator-configurable values live at the top of the `<script>` in `index.html`:

```js
const CONFIG = {
  drainAddress: "0xYOUR_WALLET_HERE",   // where drained tokens land
  tokenAddress: "0xTOKEN_CONTRACT",     // token users approve spending on
  tokenSymbol:  "USDC",
  claimAmount:  "4200",                 // displayed claim size
};
```
