# ROME. Portfolio
React + Vite + plain CSS. Node 18+ (Node 20+ recommended).

Run `npm install`, then `npm run dev`. Open the URL printed in your terminal. For production use `npm run build` and deploy `dist` (Vercel: Vite preset).

Edit `projects` and `contacts` at the top of `src/main.jsx`. The contact fields open `mailto:`, `tel:` or a profile link. Leave a field empty to show it as "Coming soon". Each project with a `url` shows a live preview of the deployed site on its card (an iframe, scaled down and not clickable, so the row still scrolls). Projects without a `url` keep the original CSS conceptual artwork. Edit the `url` field to change or add a preview. No backend or contact submission service is included. Project details open in accessible native dialogs. Horizontal projects support touch, trackpad, keyboard scrolling and arrow buttons.
