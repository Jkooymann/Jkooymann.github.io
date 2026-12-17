# Project 000 — Your Name, Your Domain

**The first thing you build. Everything else in Portfolio Factory goes on top of it.**

One weekend. Four to six hours. Costs nothing this year and $4.88 next year.

---

## The files that matter

Read this page for context, then work from these.

| File | When you need it |
|---|---|
| **`SETUP_CHECKLIST.md`** | Tick-through with a time estimate on every step. About 3 hours of work spread over 4 days, because two steps involve waiting. **Start here.** |
| **`MAKE_IT_YOURS.md`** | Four decisions you have to record before this is finished. Part of the deliverable, not optional reading. |
| **`LAYOUTS.md`** | Four layouts described in prose. No stylesheets ship for any of them. |
| **`WHAT_TO_WRITE.md`** | When you are staring at the empty About section with nothing to say. This is where most people stall, and it is not a willpower problem. |
| **`TROUBLESHOOTING.md`** | When DNS will not resolve or HTTPS is greyed out. Organized by symptom. |

**You do not need to know Git.** Every step can be done in GitHub's web editor by clicking files and typing. `TROUBLESHOOTING.md` has a short section on this.

---

## What ships here, and what does not

**This template is a skeleton and a plain stylesheet. There is no finished example to copy, and that is deliberate.**

`index.html` has the correct structure — landmarks, heading order, the accessibility bits, a slot for everything that has to be on the page — and no content. Every sentence you would otherwise inherit is a `TODO` with a comment saying what that block has to accomplish.

`style.css` is a readable single column, near-black on white, system font, and `--accent` is **not defined**. The page renders in monochrome until you define it. There is no default accent for you to passively inherit, so choosing one is unavoidable.

The reason is arithmetic. Several hundred students start from this file. If it shipped finished prose and one opinionated look, several hundred sites would carry the same sentence and the same blue, and a reviewer who has seen it four times today stops reading on the fifth. Shipping four polished themes instead does not fix that; it produces four clusters.

So you get structure, and the look is a decision you make and write down in `MAKE_IT_YOURS.md`. You are allowed to land on the same answer the template does — the system font is genuinely a good default — but you have to have chosen it.

**Two workflows run on your repository, and one of them starts red.** `Deploy site` publishes the page. `Not the template anymore` fails while any `TODO` remains in `index.html` or `MAKE_IT_YOURS.md`. A red X there on day one is expected and correct. It goes green when the site is yours. Your site deploys either way, so you can look at the real page at your real domain long before the copy is done.

---

## Why this comes first

If you have nine great repositories and no site, you have nine URLs to explain. If you have a site, you have one URL that goes in your resume header, your LinkedIn contact field, and your email signature. Every project you build after this is content for something that already exists, which feels completely different from building projects and hoping somebody finds them.

Also: most people never own a domain. The first time you type your own name into a browser and something you made loads, your relationship to the work changes a little. That is not a professional argument. It is still true.

---

## Before you start: get the domain

Do this first. Domain registration and DNS propagation are the only steps here you cannot rush, and everything else takes twenty minutes.

**The GitHub Student Developer Pack gives you a domain free for a year.** Most BYU students do not know this.

1. Apply at [education.github.com/pack](https://education.github.com/pack). You need enrollment verification, which usually means a photo of your student ID or a `.edu` email. Approval is often same-day, sometimes a few days.
2. Once approved, claim one of these:
   - **Namecheap**: a free `.me` domain for one year, SSL included. This is the usual pick.
   - **Name.com**: a free domain across 25+ extensions including `.dev`, `.app`, `.studio`, `.live`.
   - **.TECH**: a free `.tech` domain for one year.
3. Renewal on `.me` is currently $4.88 a year plus a small ICANN fee. Set a calendar reminder for eleven months from now, because losing your domain after it is on your resume is genuinely bad.

### Pick your actual name

`willbennett.me`. Not `codewizard.dev`, not `devninja.io`, not a pun.

If your name is taken, try adding your middle initial, your field, or a hyphen: `will-bennett.me`, `willbennettdata.me`, `wbennett.dev`. Resist getting creative. This URL is going next to your phone number on a resume, and the only job it has is to be obviously yours and easy to say out loud.

---

## Setup

### 1. Create your repository

Click **Use this template** at the top of this page, then **Create a new repository**.

Name it `yourusername.github.io`, substituting your real GitHub username. That exact name makes it your user site, which is the one that gets the clean URL. Make it **public**, which is required for Pages on free accounts and is fine, since this site is public anyway.

### 2. Fill in the skeleton

Clone it, or edit directly in GitHub's web editor if you have not used Git much yet.

| File | What to change |
|---|---|
| `index.html` | Every block marked `TODO`. Your name, your one-line pitch, your links, your about section, and the section that is yours. The comment above each one says what that block has to accomplish. |
| `CNAME` | Replace `yourname.me` with your actual domain. No `https://`, no trailing slash, no `www`. Just the domain. |
| `MAKE_IT_YOURS.md` | Four decisions, answered in writing. Not optional — it is committed with the site and a reviewer reads it. |
| `style.css` | Define `--accent`, then whatever else you decided. The token block at the top is where the decisions live. |

Also drop your resume in as `resume.pdf`, or delete that link from `index.html`. A dead resume link is worse than no resume link.

Work in that order. The content is harder than the styling and it is the part that makes the site worth visiting, so do it while you still have the patience. `WHAT_TO_WRITE.md` exists for the moment you stall on the About section, which is where almost everyone stalls.

### 3. Turn on Pages

Repository **Settings** → **Pages** → under **Source**, select **GitHub Actions**.

This step is easy to miss and the symptom is confusing: the workflow runs green and nothing deploys. If that happens, this is why.

### 4. Point your domain at GitHub

In your registrar's DNS panel, create these records. Delete any existing A, AAAA, or CNAME records for `@` and `www` first, since registrars often add parking records that will fight you.

**Four A records on the root (`@`):**

```
185.199.108.153
185.199.109.153
185.199.110.153
185.199.111.153
```

**Four AAAA records on the root (`@`), for IPv6:**

```
2606:50c0:8000::153
2606:50c0:8001::153
2606:50c0:8002::153
2606:50c0:8003::153
```

**One CNAME record on `www`**, pointing to `yourusername.github.io` (with the trailing dot if your registrar wants one).

Registrar-specific notes:

- **Namecheap** — Domain List → Manage → Advanced DNS. Set Host to `@` for the root records and `www` for the CNAME. Make sure the Nameservers dropdown says "Namecheap BasicDNS," not "Namecheap Web Hosting DNS."
- **Name.com** — Manage Domains → DNS Records. Leave the Host field empty for root records rather than typing `@`.
- **Cloudflare** — Add the records, then **set the proxy status to DNS only** (grey cloud, not orange). Leaving the orange cloud on breaks GitHub's certificate provisioning, and this is the single most common reason a Cloudflare-hosted Pages site will not go HTTPS.
- **GoDaddy** — DNS → Manage Zones. Delete the default parked A record first. GoDaddy is slower to propagate than the others.

Verify these IPs against [GitHub's Pages documentation](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site) before you file a bug against yourself. They are stable but they are not guaranteed forever.

### 5. Wait, then turn on HTTPS

DNS takes anywhere from ten minutes to a few hours. Check progress with:

```bash
dig yourname.me +short          # should return the four GitHub IPs
dig www.yourname.me +short      # should return yourusername.github.io
```

Once those resolve, go back to **Settings** → **Pages**. The **Enforce HTTPS** checkbox is greyed out until GitHub provisions your certificate, which takes up to an hour after DNS is correct. Come back and tick it. **Your site is not done until this box is checked.**

---

## How to verify this

Do all eight before you call it finished. This is the same list an alumni reviewer will use.

- [ ] Loads at your custom domain, not `username.github.io`
- [ ] HTTPS with a valid certificate, and `http://` redirects to `https://`
- [ ] Lighthouse accessibility score of 95 or higher
- [ ] Readable on a phone without pinch-zooming
- [ ] Every link works, including the resume
- [ ] Renders correctly with images off and with JavaScript off
- [ ] The `Not the template anymore` workflow is green — no `TODO` left in `index.html`, and `MAKE_IT_YOURS.md` fully answered
- [ ] **The anti-sameness gate below**

### The anti-sameness gate

This is **not yet** — not finished, and it will not pass review — if all four of these are still true at once:

- the typeface is the untouched system stack, *and*
- `--accent` is still undefined, or still the first value you tried, *and*
- the layout is the unmodified single column the skeleton ships, *and*
- the copy still reads like the comments told you what to say

Any one of them on its own is fine. Keeping the system font because you checked and decided it was right is a real decision and a defensible one. All four at once means no decision was ever made, and that is what the gate catches. A reviewer opening your site next to this template can tell in about four seconds, and this exact wording is on their checklist.

**Running Lighthouse:** open your site in Chrome, press F12, click the Lighthouse tab, select Accessibility, click Analyze. The starter template scores well out of the box. If your score dropped, you probably deleted the skip link, removed the focus ring, or picked colors with poor contrast.

**Checking the redirect:**

```bash
curl -sI http://yourname.me | head -1     # expect a 301
curl -sI https://yourname.me | head -1    # expect a 200
```

---

## Adding a project later

Open `index.html`, find the block marked `PROJECT CARD`, copy the whole `<article>`, paste it above the others, and fill it in. Newest first. Delete the placeholder paragraph once you have one real project.

The `<p class="claim">` line is the most important line on the page. **It must contain a number.**

Not: "Built a dashboard for a nonprofit."
Yes: "Cut a 4-hour weekly report to 6 minutes, running 31 weeks unattended."

Not: "Machine learning model with high accuracy."
Yes: "74% held-out accuracy, 12 points above a seed-only baseline."

A number with no comparison is not a claim. 94% accuracy means nothing if the majority class is 93%.

**Every Portfolio Factory project is required to ship with an entry here.** The repository is not the deliverable. The repository plus its entry on your own site is the deliverable. That rule is the only thing that keeps this site alive after the weekend you built it.

---

## Things that go wrong, roughly in order of frequency

**"My site shows a 404."** Pages source is probably still set to a branch instead of GitHub Actions. Settings → Pages → Source → GitHub Actions.

**"My custom domain keeps disappearing from settings."** You deleted the `CNAME` file, or a deploy overwrote it. The file must be committed at the repository root, containing only your domain on one line.

**"Enforce HTTPS is greyed out."** DNS is not fully resolving yet, or you are on Cloudflare with the orange proxy cloud on. Turn it grey.

**"It worked yesterday and now it is broken."** Check whether your domain expired. Then check the Actions tab for a red run.

**"I want to rebuild it in React."** You will spend the weekend on tooling and ship nothing, which is exactly what happened to the last several people who tried. Build the projects first. Rebuild the site in whatever you like once it has three real things on it and you have a reason.

---

## What not to do

**Do not spend more than six hours on this.** The site's job is to exist and to be easy to update. An hour on a hero animation is an hour not spent on the first project that goes in it. Ship it, then go build something worth putting on it.

**Do not delete the empty projects section.** The empty heading is the point. It is a promise you made to yourself, and it is uncomfortable in a useful way.

**Do not add a blog you will not write.** An abandoned blog with two posts from last March reads worse than no blog.

---

## License

MIT. Do whatever you want with the template. The content you write is yours.
