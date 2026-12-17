# Troubleshooting

Start at the symptom that matches yours. Each one is a decision tree, so follow it in order rather than trying things at random.

**The single best debugging move:** get the site working at `https://yourusername.github.io` *before* you touch DNS. Debugging the site and the domain simultaneously is several times harder than doing them one at a time, and almost every confusing problem below comes from someone doing both at once.

---

## "My site shows a 404"

**Does `https://yourusername.github.io` work?**

**No →** The site itself is not deploying. Check in this order:

1. **Settings → Pages → Source.** Does it say **GitHub Actions**? If it says "Deploy from a branch," that is your problem. This is the most common cause by a wide margin, and the symptom is confusing because the deploy runs green while nothing appears.
2. **Actions tab.** Is there a green checkmark on the most recent run? If it is red, click it and read the error. If there are no runs at all, you have not pushed a commit to `main` since enabling Pages. Make any small change and push.
3. **Is your repository public?** Pages requires public repositories on free accounts.
4. **Is `index.html` at the root** of the repository, not inside a folder?

**Yes, the GitHub URL works but my custom domain 404s →** Skip to *"My custom domain does not resolve"* below.

---

## "My custom domain does not resolve"

Run this, or use [dnschecker.org](https://dnschecker.org) if you would rather not open a terminal:

```bash
dig yourname.me +short
```

**Nothing comes back →** Your DNS records have not propagated or were not saved. Wait thirty minutes and check again. If it is still empty after two hours, go back to your registrar and confirm the records actually saved. Many panels require an explicit save or checkmark click that is easy to miss.

**The wrong IPs come back →** You have leftover records fighting the new ones. Delete every A, AAAA, and CNAME record on `@` and `www`, then add only the eight GitHub records. Registrars add parking records by default and they do not remove themselves.

**The right four IPs come back but the site still 404s →**

1. **Is there a `CNAME` file at the root of your repository** containing exactly your domain, one line, no `https://`, no `www`, no trailing slash?
2. **Settings → Pages → Custom domain.** Does it show your domain? If the field is empty, type it in and save.
3. Give it ten more minutes. GitHub caches domain configuration briefly.

---

## "My custom domain keeps disappearing from Settings"

You deleted the `CNAME` file, or a deploy overwrote it.

The file must be committed at the repository root, named exactly `CNAME` in all caps with no extension, containing only your domain on one line. When GitHub cannot find it, it clears the custom domain setting, which is why this looks like the setting is randomly resetting itself.

The starter template includes this file. If you cleaned up "unnecessary" files, this is the one you should not have removed.

---

## "Enforce HTTPS is greyed out"

Three causes, in order of likelihood.

1. **DNS is not fully resolving yet.** GitHub will not request a certificate until it can confirm the domain points at them. Confirm `dig` returns the four GitHub IPs, then wait up to an hour.

2. **You are on Cloudflare with the orange proxy cloud on.** Set the proxy status to **DNS only**, the grey cloud. The orange cloud makes GitHub see Cloudflare's servers rather than your DNS, so certificate provisioning never completes. This causes more failures than everything else on this page combined.

3. **You are missing the AAAA records.** Add all four IPv6 addresses. Certificate provisioning is more reliable with them present.

Once it un-greys, tick it. Your site is not finished until you do, and an unencrypted personal site on a resume is a small but real negative signal.

---

## "It worked yesterday and now it is broken"

1. **Did your domain expire?** Check your registrar. This is why the setup checklist tells you to set an 11-month reminder.
2. **Actions tab, most recent run.** Red X?
3. **Did you edit `index.html` and break the HTML?** Open the browser console with F12 and look at the Console tab.
4. **Did you delete the `CNAME` file?** See above.

---

## "My Lighthouse accessibility score dropped"

The template ships scoring well. If yours fell, you almost certainly did one of these:

- **Deleted the skip link.** The `<a class="skip-link">` at the top of `<body>`. It looks like it does nothing because it is hidden until a keyboard user tabs to it.
- **Removed the focus outline** to make things look cleaner. The `:focus-visible` rule in `style.css`. Keyboard users need it to know where they are on the page.
- **Changed the colors to something low-contrast.** Light grey text on white is the usual culprit. Check your pair at [webaim.org/resources/contrastchecker](https://webaim.org/resources/contrastchecker/) and aim for 4.5:1 or better.
- **Added an image with no `alt` text.** Every `<img>` needs one. If it is purely decorative, use `alt=""`.
- **Skipped a heading level,** for example an `<h1>` followed by an `<h3>`. Headings must descend in order.

---

## "The GitHub Student Pack rejected me"

Usually the enrollment evidence. Try:

- Apply from your `@byu.edu` address rather than a personal one
- Upload a photo of your student ID **with a visible current date**, or a class schedule with your name and the term on it
- A dated enrollment verification letter from the registrar works reliably

If you are denied, you can reapply. In the meantime, `.me` domains cost roughly $5 to $10 a year at full price, which is worth paying rather than blocking on the application. Do not let this stop the project.

---

## "I do not know Git and the web editor is confusing"

You do not need Git for this project. In your repository on github.com:

- **Edit a file:** click the file, then the pencil icon, make changes, scroll down, click **Commit changes**
- **Add a file:** **Add file** → **Create new file**, or **Upload files** for your resume PDF
- **Delete a file:** click it, then the trash icon

Every commit triggers a deploy. Give it about a minute, then refresh your site.

Learning Git properly is worth doing and it is not this project's job. Project 000 exists to get you a domain, not to teach you rebasing.

---

## Still stuck

Before asking anyone, gather these four things. Having them will usually solve it on its own, and if it does not, it turns a ten-message exchange into one:

1. Your repository URL
2. Your domain
3. The output of `dig yourname.me +short`
4. A screenshot of **Settings → Pages**

Then post in the Portfolio Factory channel, or bring it to the BCC. Someone has hit your exact problem, probably this week.
