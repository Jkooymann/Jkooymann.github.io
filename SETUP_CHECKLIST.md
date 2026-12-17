# Project 000: the tick-through

Print this, or keep it open in a tab. Every step has a time estimate. If a step takes more than double its estimate, that is a signal to check `TROUBLESHOOTING.md` rather than to keep pushing.

**Total working time: about 3 hours.** The calendar time is longer because two steps involve waiting on other people's computers.

---

## Before you begin

You need a GitHub account and about ten minutes to prove you are a student. Everything else is free.

If you have never used Git, that is fine. Steps 4 through 6 can be done entirely in GitHub's web editor by clicking on files and typing. You will not touch a terminal unless you want to.

---

## Day 1: apply and wait

Do this part first even if you are not going to build anything for a week. The waiting is the long pole.

- [ ] **Apply to the GitHub Student Developer Pack** · *10 min*
      [education.github.com/pack](https://education.github.com/pack). You need proof of enrollment: a photo of your student ID with the date visible usually works, or apply from your `@byu.edu` address.

- [ ] **Wait for approval** · *a few hours to a few days*
      Nothing to do here. Go to class.

---

## Day 2: claim your name

- [ ] **Decide on your domain** · *10 min*
      Your actual name. `willbennett.me`, not `codewizard.dev`. If your name is taken, try a middle initial, a hyphen, or your field: `will-bennett.me`, `wbennett.dev`, `willbennettdata.me`.
      Say it out loud. You will be reading it to a recruiter over the phone.

- [ ] **Register it** · *10 min*
      Through Namecheap for a free `.me`, or Name.com for `.dev`, `.app`, `.studio`, and others. Both are in the Student Pack.

- [ ] **Set a calendar reminder for 11 months from today** · *1 min*
      Titled "renew my domain." Renewal is about $5. Losing your domain after it is printed on a resume is genuinely bad and entirely avoidable.

---

## Day 3: build it

This is the actual work. Block two hours.

- [ ] **Create your repository from the template** · *5 min*
      Click **Use this template** at the top of the starter repo, then **Create a new repository**.
      Name it `yourusername.github.io`, using your real GitHub username. Set it to **Public**.

- [ ] **Write your content** · *45-60 min*
      Open `index.html` and replace every block marked `TODO`. The comment above each one says what that block has to accomplish; none of them say what to write.
      **If you do not know what to write, stop and read `WHAT_TO_WRITE.md`.** That file exists because this is the step where most people stall, and staring at the file longer does not help.
      There is no finished example in this repository to copy from. That is deliberate — see "What ships here, and what does not" in the README.

- [ ] **Make four decisions and write them down** · *20-30 min*
      Open `MAKE_IT_YOURS.md` and answer all four: typeface, accent color, layout archetype, section order. Read `LAYOUTS.md` before you answer the third.
      `--accent` is undefined in `style.css` and the page is monochrome until you define it. Pick one color, and name the exact places it is allowed to appear.
      This file is committed with the site and a reviewer reads it. It is part of the deliverable, not a worksheet.

- [ ] **Set your domain in the `CNAME` file** · *2 min*
      Replace `yourname.me` with your actual domain. No `https://`, no `www`, no trailing slash. Just the domain, on one line, nothing else.

- [ ] **Add your resume** · *10 min*
      Drop it in as `resume.pdf`. If you do not have one yet, delete that link from `index.html`. **A dead resume link is worse than no resume link.**

- [ ] **Turn on Pages** · *2 min*
      Repository **Settings** → **Pages** → under **Source**, select **GitHub Actions**.
      This step is easy to miss and the symptom is confusing: the deploy runs green and nothing appears.

- [ ] **Confirm it works on the GitHub URL first** · *5 min*
      Visit `https://yourusername.github.io`. Your site should be there.
      **Do not move on until this works.** Debugging the site and the DNS at the same time is much harder than debugging them one at a time.

---

## Day 3, later: point the domain

- [ ] **Delete existing DNS records** · *5 min*
      In your registrar's DNS panel, remove any A, AAAA, or CNAME records already on `@` and `www`. Registrars add parking records by default and those will fight you.

- [ ] **Add four A records on `@`** · *5 min*
      ```
      185.199.108.153
      185.199.109.153
      185.199.110.153
      185.199.111.153
      ```

- [ ] **Add four AAAA records on `@`** · *5 min*
      ```
      2606:50c0:8000::153
      2606:50c0:8001::153
      2606:50c0:8002::153
      2606:50c0:8003::153
      ```

- [ ] **Add one CNAME record on `www`** · *2 min*
      Pointing to `yourusername.github.io`.

- [ ] **If you use Cloudflare, set the proxy to DNS only** · *1 min*
      Grey cloud, not orange. The orange cloud breaks GitHub's certificate provisioning, and this is the single most common reason a Cloudflare site will not go HTTPS.

- [ ] **Wait** · *10 min to a few hours*
      Check with `dig yourname.me +short`, or use [dnschecker.org](https://dnschecker.org) if you would rather not open a terminal. You are waiting to see those four GitHub IPs come back.

---

## Day 4: finish it

- [ ] **Enforce HTTPS** · *2 min, after up to an hour of waiting*
      **Settings** → **Pages** → tick **Enforce HTTPS**.
      The checkbox is greyed out until GitHub finishes provisioning your certificate, which can take an hour after DNS resolves. Come back later. **Your site is not done until this box is ticked.**

- [ ] **Run Lighthouse** · *5 min*
      Open your site in Chrome, press F12, click **Lighthouse**, tick **Accessibility**, click **Analyze**.
      The template scores well out of the box. If yours dropped, you probably deleted the skip link, removed the focus ring, or changed the colors to something low-contrast.

- [ ] **Check it on your phone** · *3 min*
      Actually open it on your actual phone. Not the browser's device simulator.

- [ ] **Click every link** · *3 min*
      Including the resume. Especially the resume.

---

## Done when all eight are true

- [ ] Loads at your custom domain, not `username.github.io`
- [ ] HTTPS with a valid certificate, and `http://` redirects to it
- [ ] Lighthouse accessibility 95 or higher
- [ ] Readable on a phone without pinch-zooming
- [ ] Every link works, including the resume
- [ ] The Projects section exists, even though it is empty
- [ ] The **`Not the template anymore`** workflow is green in the Actions tab
- [ ] The anti-sameness gate below

The empty Projects section is not a mistake. The empty heading is a commitment device and it is supposed to feel slightly uncomfortable.

### The anti-sameness gate

**Not yet** if all four of these are still true at once: the typeface is the untouched system stack, `--accent` is still undefined or still the first value you tried, the layout is the unmodified single column, and the copy still reads like the comments told you what to say.

Any one of them alone is fine — a decision to keep a good default is still a decision. All four means none was ever made. This same wording is on the alumni reviewer's checklist.

---

## Then stop

Seriously. Close the laptop.

The site's job is to exist and to be easy to update. Every additional hour spent on a hero animation is an hour not spent on the first project that goes in it, and the first project is the thing anyone will actually care about.

Go pick a Starter project. [**D0 — Three Questions**](https://github.com/byu-is-bcc/pf-d0-three-questions) if you like data, [**V0 — One Page That Does Something**](https://github.com/byu-is-bcc/pf-v0-one-page) if you like building. Both are four to six hours and neither requires anything you have not already done.
