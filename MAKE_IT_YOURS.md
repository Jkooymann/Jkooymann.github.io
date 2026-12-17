# Make it yours

**Commit this file with the rest of your site. It is part of the deliverable.**

This is a decision record, not a set of instructions. Four questions, and you answer them in writing before you call Project 000 finished.

The reason it exists: several hundred students start from the same template. The ones who never make a decision end up with the same site, and a recruiter who has seen that site four times today stops reading. Writing the answer down is what turns a default into a decision. You can make the same choice the template makes — but you have to say that you chose it, and why.

None of these answers need to be long. Two sentences each is plenty. They need to be *true*.

---

## 1. Typeface

The template ships with the system font stack. It loads instantly, makes no network request, and looks native on every platform, which are real advantages and not nothing.

If you keep it, say so and say why. If you replace it, say what you replaced it with and what it cost you — a webfont is a network request, and a slow one shows up in the Lighthouse score you are graded on.

> **What I chose:**
> `TODO`
>
> **Why:**
> `TODO`

---

## 2. Accent color

`--accent` is not defined in `style.css`. The page renders in monochrome until you define it. This is deliberate: there is no default for you to passively inherit, so choosing one is unavoidable.

Pick one. One. An accent that appears on every element is not an accent, it is a second body color.

Then name the exact places it is allowed to appear. Being specific here is the whole exercise — "used for highlights" is not an answer, "links, the claim line, and the focus ring, nowhere else" is.

Check it before you commit: anything at body text size needs 4.5:1 contrast against your background or your accessibility score drops below the bar. [webaim.org/resources/contrastchecker](https://webaim.org/resources/contrastchecker/)

> **My accent:**
> `TODO` (hex value)
>
> **It appears in exactly these places:**
> `TODO`
>
> **Contrast ratio against my background:**
> `TODO`

---

## 3. Layout archetype

`LAYOUTS.md` describes four. None of them ship as a stylesheet, so whichever you pick, you implement it. That is intentional — picking from four finished designs produces four clusters, which is the same problem as one template with extra steps.

Name the one you built, or name the one you started from and describe what you changed.

> **Archetype:**
> `TODO`
>
> **Why this one suits what I want to show:**
> `TODO`

---

## 4. Section order

The skeleton ships About, then Projects, then the section that is yours. That order is not considered — it is just the order the file was written in.

Decide who you want reading this page. A recruiter scanning for evidence wants different things first than a professor you are asking for a research spot, or an engineer you met at a conference. Order the page for that reader.

> **My order:**
> `TODO`
>
> **The reader I ordered it for, and why that order serves them:**
> `TODO`

---

## 5. The thing that is yours

`index.html` has a required section for one thing nobody else would have thought to put on their site. Not a hero animation and not a skills bar chart — those are decoration, and everyone's decoration looks the same. Content.

A running list of what you are reading and what you thought of it. A build log with dated entries. The one problem you keep coming back to and have not solved. A list of things you have been wrong about. A map of everywhere you have worked.

> **What I added:**
> `TODO`
>
> **Why it belongs on a page about me:**
> `TODO`

---

## The gate

Project 000 is **not yet** — not finished, not passing review — if all four of these are still true at once:

- the typeface is the untouched system stack, *and*
- `--accent` is still undefined or still the first value you tried, *and*
- the layout is the unmodified single column the skeleton ships, *and*
- the copy still reads like the comments told you what to say

That is a reviewable line, not encouragement. An alumni reviewer opening your site next to the template will be able to tell in about four seconds, and the same gate appears on their checklist.

Note what it does **not** say. Any one of those four being template-default is fine. Keeping the system font because you checked and decided it was right is a decision, and it is a defensible one. Keeping all four because you never opened this file is not.
