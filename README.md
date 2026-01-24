# Penguin Coin Tracker

A fun website that displays a penguin that grows based on your token's market cap.

## Features

- Real-time market cap tracking via DexScreener API
- Penguin grows logarithmically with market cap
- Milestone celebrations with confetti
- Works with any Solana token (pump.fun, Raydium, etc.)
- Saves your token address locally

## Setup

1. Open `index.html` in a browser, or deploy to any static hosting
2. Enter your token's mint address
3. Watch the penguin grow!

## Deploy

### Vercel (easiest)
```bash
npx vercel
```

### Netlify
Drag and drop the folder to netlify.com/drop

### GitHub Pages
1. Push to a GitHub repo
2. Go to Settings > Pages
3. Select "main" branch and save

## Configuration

Edit these values in the `<script>` section of `index.html`:

```javascript
const CONFIG = {
  BASE_SIZE: 100,        // Starting penguin size (px)
  MAX_SIZE: 500,         // Maximum penguin size (px)
  CAP_FOR_MAX: 1000000,  // Market cap for max size ($1M)
  UPDATE_INTERVAL: 10000, // Refresh interval (10 sec)
  MILESTONES: [1000, 5000, 10000, 50000, 100000, 250000, 500000, 1000000]
};
```

## Customization

### Change the penguin
Replace the SVG in `#penguin-container` with your own image:
```html
<img id="penguin" src="your-penguin.png" alt="Penguin" />
```

### Change colors
Edit the CSS gradients for background, text, and progress bar.
