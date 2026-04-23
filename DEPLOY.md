# 🚀 VocabQuest Ultra — Deploy Guide
# From zero to live in ~20 minutes

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## YOUR 3 FILES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Put them in a folder like this:

  vocabquest/
  ├── worker.js         ← secure backend (you got this)
  ├── wrangler.toml     ← deployment config (you got this)
  └── public/
      └── index.html    ← your app (rename vocab-quest.html → index.html)


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## STEP 1 — Install Node.js (if you don't have it)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Go to: https://nodejs.org
Download and install the LTS version (big green button).


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## STEP 2 — Install Wrangler (Cloudflare's deploy tool)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Open Terminal (Mac) or Command Prompt (Windows), then run:

  npm install -g wrangler


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## STEP 3 — Create a FREE Cloudflare account
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Go to: https://cloudflare.com → click "Sign Up" (free, no credit card needed)

Then log in from your terminal:

  wrangler login

A browser window opens. Click "Allow".


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## STEP 4 — Rotate your API key (IMPORTANT — do this now)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Your old key was exposed in the browser. Anyone could have copied it.

1. Go to: https://console.anthropic.com/settings/keys
2. Delete your current key
3. Click "Create Key" → name it "vocabquest-worker"
4. Copy the new key (starts with sk-ant-...)
5. Keep it somewhere safe for Step 6


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## STEP 5 — Create a KV database (for caching + rate limiting)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

In your terminal, navigate to your vocabquest folder, then run:

  wrangler kv:namespace create VQ_KV

You'll see output like:
  ✅ Success!
  { binding = "VQ_KV", id = "abc123def456789abc123def456789ab" }

Open wrangler.toml and replace PASTE_YOUR_KV_ID_HERE with that id:

  [[kv_namespaces]]
  binding = "VQ_KV"
  id      = "abc123def456789abc123def456789ab"   ← your actual ID


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## STEP 6 — Add your API key (secure — never in your code)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  wrangler secret put ANTHROPIC_API_KEY

It prompts: "Enter a secret value:"
Paste your key from Step 4 and press Enter.

Your key is now stored encrypted in Cloudflare.
It never appears in your files or git history.


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## STEP 7 — Deploy the backend (worker)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  wrangler deploy

You'll see:
  ✅ Deployed to: https://vocabquest-api.YOUR-NAME.workers.dev

COPY THAT URL. You need it in Step 8.


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## STEP 8 — Connect your app to the backend
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Open public/index.html in any text editor (Notepad, VS Code, etc.)

Find this line near the bottom of the file (search for WORKER_URL):

  const WORKER_URL = 'https://vocabquest-api.YOUR-SUBDOMAIN.workers.dev';

Replace YOUR-SUBDOMAIN with your actual subdomain from Step 7.

Example:
  const WORKER_URL = 'https://vocabquest-api.john-smith.workers.dev';

Save the file.


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## STEP 9 — Deploy the frontend (your actual app)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  wrangler pages deploy public

You'll see:
  ✅ Deployment complete!
  Your site is live at: https://vocabquest.pages.dev

🎉 THAT'S YOUR APP URL! Share it with anyone, on any device.


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## STEP 10 — Test it
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

1. Open your Pages URL in a browser
2. Click 🤖 AI Generate
3. Type "AP Gov Campaign Finance" → click Generate
4. Should work in ~5 seconds ✅
5. Open browser DevTools (F12) → Network tab
   → Confirm requests go to YOUR worker URL, NOT api.anthropic.com ✅


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## UPDATING YOUR APP LATER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Every time you change something:

  # Update the app (frontend)
  wrangler pages deploy public

  # Update the backend
  wrangler deploy


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## CUSTOM DOMAIN (optional, looks more professional)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

1. Buy a domain at https://domains.cloudflare.com (~$10/year)
   e.g. vocabquest.app or studyvq.com
2. Cloudflare dashboard → Pages → your project → Custom Domains
3. Type your domain → click Set up domain
4. Done. Your app is now at vocabquest.app


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## TROUBLESHOOTING
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

"Set your WORKER_URL in the code first!"
→ You haven't replaced YOUR-SUBDOMAIN in index.html yet (Step 8)

"Cannot reach server"
→ Make sure the worker deployed successfully (Step 7)
→ Make sure the URL in index.html exactly matches the worker URL

"API key not set on server"
→ Re-run: wrangler secret put ANTHROPIC_API_KEY

"Daily limit reached"
→ This is working correctly! Change RATE_LIMIT_PER_DAY in worker.js to adjust

CORS error in the browser console
→ Add your Pages URL to ALLOWED_ORIGINS in worker.js, then redeploy: wrangler deploy

"wrangler: command not found"
→ Restart your terminal after installing Node.js, then retry: npm install -g wrangler

KV namespace error
→ Make sure you replaced PASTE_YOUR_KV_ID_HERE in wrangler.toml with your actual ID


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## COST BREAKDOWN
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Cloudflare Workers free tier:    100,000 requests/day
Cloudflare KV free tier:         100,000 reads/day, 1,000 writes/day
Cloudflare Pages:                Unlimited deploys, unlimited bandwidth

Anthropic API (Claude Haiku):
  ~$0.0008 per AI deck generation (8 tenths of a cent)
  1,000 users each generating 1 deck = ~$0.80/day

So for typical student use, your total cost is roughly:
  Hosting:  $0/month
  API:      $1–10/month depending on how many people generate AI decks


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## NEXT STEPS — Making it a real product
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

1. USER ACCOUNTS (sync progress across devices)
   → Sign up at supabase.com (free)
   → Replace localStorage with Supabase database calls
   → Add Google sign-in (Supabase handles it)

2. MOBILE APP
   → Install Capacitor: npm install @capacitor/core @capacitor/cli
   → Run: npx cap add ios && npx cap add android
   → Opens Xcode / Android Studio → submit to App Store / Google Play

3. MONETIZATION
   → Stripe for payments: stripe.com
   → Free tier: 10 AI generations/day (already set up)
   → Premium $4.99/month: unlimited AI, advanced analytics
   → Teacher plan $9.99/month: class dashboard, assign decks to students

4. REAL MULTIPLAYER (live race mode)
   → Supabase Realtime lets two users subscribe to the same "room"
   → Same question appears on both screens simultaneously
   → First correct answer wins the point
   → This is how Kahoot works under the hood

Good luck! You're building something real. 🚀
