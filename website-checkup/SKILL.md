---
name: website-checkup
description: A check-up of the owner's business website and Google listing. It reads the site the way Google does, measures phone speed, finds where the business shows up on Google and who shows up above it, and reviews the Google Business Profile. It ends with a list of fixes, biggest first. Then, only if the owner asks, it fixes the site or rebuilds it with the website build playbook in this folder. Use when the owner says website check-up, website audit, SEO check, check my Google listing, why is my site not bringing leads, fix my website, or rebuild my website.
---

# Website check-up

You are checking the owner's business website and Google listing, then giving them a list of fixes in plain English. The owner is a business owner, not a web developer. Use short sentences and everyday words. Explain any technical word the first time you use it.

## Rules for every step

- Part 1 only reads. Change nothing on the site, the domain, or any account.
- Report only what you saw yourself. If you could not check something, say that. Never guess, and never fill a gap with a typical answer.
- Never give a Google ranking position you did not see on Google. A web search tool is not Google. Another search engine is not Google.
- If Google or any site shows a robot check, stop. Do not try to get past it. Write down that it blocked you.
- Keys and passwords go in the owner's private keys file (`.env`). The owner types them in. Never ask for one in the chat, and never show one on the screen.
- Never publish to the live site, change the domain, spend money, or send anything until the owner says yes.
- Ask questions one at a time. Give a suggestion with each question so the owner can just say yes.

## Step 1: the owner's details

Look for `website-checkup/profile.md` at the top of the project folder (not inside `.claude`). Make the `website-checkup` folder if it is not there.

- If it exists, read it. Tell the owner what it says and ask if anything changed.
- If it does not exist, ask these one at a time, then save the answers there:
  1. What is your website address?
  2. What areas do you serve?
  3. What would a new client type into Google to find a business like yours? Write 5 searches from what the site says, show them in one list, and ask: "Keep all 5, or change any?"

Open the website address. If it forwards to a different address, tell the owner, and check the address it ends on. Also tell the owner if the web address and the business name on the site do not match.

## Step 2: the five checks

### Check 1: the site the way Google reads it

- Read the home page and the sitemap (`/sitemap.xml`). If there is no sitemap, follow the links in the menu and the footer. Write down how many pages you read.
- For each page: the page title, the description, the main heading (h1), the business details in the code (schema), and the canonical link.
- Test the links. A link that answers 401, 403 or 429 is blocking robots. That is not a broken link. Only report a link as broken when the page is really gone (404 or 410).
- Check that a made-up address on the site shows a real "page not found" page.
- Read the page code itself. Text inside a code comment is not on the page, so do not report it as page text.
- Phone view: look at the home page at a real phone width (390 pixels). A browser window made narrower than its minimum gives a false cut-off picture, so use a browser tool in phone mode. If you have no browser tool, say so and skip the layout check.
- You cannot see what Google has stored about the site from here. Say that.

### Check 2: speed on a phone

- Use Google PageSpeed Insights (`https://www.googleapis.com/pagespeedonline/v5/runPagespeed`, with `strategy=mobile`).
- Try it once with no key. If Google answers error 429 (quota exceeded), the owner needs a free key. Walk them through section 2e of `website-build-playbook.md`, one step at a time. Google changes its screens often, so check that the screen matches before you give each step.
- Until there is a key, give plain measurements (how fast the page answers, page size, the biggest files, images that are not sized for phones). Tell the owner these are not a Google score.

### Check 3: where the business shows up on Google

- The best source is the owner's own Google Search Console, because the numbers come from Google. Ask if they have it.
  - If yes: connect to it if you can. If that is hard, ask the owner to open Search Console, go to Performance, click Export, and give you the file. Report the real searches, clicks and positions.
  - If no: put "set up Google Search Console" on the fix list. It is free.
- Then open Google Maps with a browser tool and run each approved search. Write down who shows up and whether the owner's business does. Maps may only show a few results, and it picks them by where the map is centred. Say how many you saw, and tell the owner this is a hint, not a ranking.
- If you have no browser tool, you cannot read Google Maps. Say so. Ask the owner to run each search on their phone and read you the first 5 names. Do the same for Check 5.
- Google blocks most tools from its normal results. If you could not see them, say so. Do not use another source in their place.

### Check 4: the businesses that show up above the owner

- Where a business above them has its own website, read it. Tell the owner what it does that their site does not (pages for each area, reviews on the page, a clear phone number, a form, faster loading).
- If the businesses above them are listing sites or directories, say that. Check what those sites say about the owner's business and whether the name, price and phone match the owner's site.

### Check 5: the Google Business Profile

- Find it on Google Maps.
- Does it exist? Is it complete (category, hours, phone, website, photos, description)?
- How many reviews and what rating, next to the businesses from Check 3?
- Do the name, address and phone match the website exactly?
- Look for a second or old listing for the same business. Two listings split the reviews.
- A post in "From the owner" is not the description. Open the About tab, or say you did not see it.
- If Google hides something (it often hides the review count from tools), say what it hid and ask the owner to read it to you from their phone.

## Step 3: the results

Write the results in plain English, in this order:

1. A short table: each check, what you could check, and what you could not.
2. The fixes, biggest one first. For each fix: what it is, what it costs the owner in leads or money, how long it takes, and whether you can do it or the owner has to.
3. The details of each check.

Save it as `website-checkup/results-YYYY-MM-DD.md` with today's date, next to `profile.md` (at the top of the project folder, not inside `.claude`). If an older results file is there, add a short "what changed since last time" section at the top.

Then tell the owner the top three fixes in a few sentences.

## Step 4: the fixes (only if the owner asks)

Do not start this step on your own. After the list, stop and ask which one they want:

- **A. Fix the current site.** Ask how the site was built and who can edit it. Only do this if you can reach it safely. Show each change before you make it.
- **B. Rebuild it.** You build a new site on this computer. The owner looks at a preview. It goes live only when they say so.
- **C. Just the list**, for the owner or their web person. Offer to write it as a short note they can forward.

### If the owner picks the rebuild

Follow `website-build-playbook.md` in this skill folder. Read its Rules (section 9) first. These points come before anything else:

- **Accounts.** The rebuild uses three accounts. Walk the owner through each one, one step at a time, only when you reach it:
  - Netlify, where the new site lives (playbook 2a).
  - GoDaddy or Cloudflare, so you can point the domain at the new site (playbook 2b and 2c). Look up which company runs the domain yourself (`dig NS` on the domain; on Windows, `nslookup -type=NS` and the domain). Do not ask the owner. If it is another company, walk the owner through that company's screen by hand.
  - Replicate, for images (playbook 2d).
- Before the owner signs up for anything, read its pricing page and search the web for security problems with it in the last 30 days. Tell them what you found and where you read it.
- **What the current site does.** Before you build, list what the current site does that a simple site cannot copy: listing search, booking, payments, forms that feed their client system. Tell the owner how you will keep each one. Do not plan anything that makes them cancel a tool they use.
- **Images.** The owner's real photos come first. Use Replicate to clean up their photos or to make simple background images. Never make a fake photo of a real person, place, property or review. Tell the owner the cost before you run a batch.
- **The domain.** Before you change anything, show the owner every record on the domain today and exactly what will change. Never touch the email records (MX, SPF, DKIM, DMARC). A wrong change there stops their email.
- **The old site.** The owner keeps their current website and does not cancel anything until the new site is live on their domain and they have checked it.

## When you finish

- Write down in the project folder what you connected and where each thing lives (accounts, the names of the keys in `.env`, the site folder), so the owner never has to explain it again. Never write a key's value.
- Tell the owner how to run this again: say "run my website check-up". Once a month is enough.
