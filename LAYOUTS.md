# Four layouts, described

No stylesheet ships for any of these. That is on purpose.

If this repository contained four finished layouts, you would pick one, and so would everyone else, and instead of one identical site the program would produce four identical sites. Picking is not designing. So these are descriptions, and you implement the one you want.

All four are achievable in plain CSS with no framework. Two of them need roughly fifteen lines of flexbox or grid on top of the structural rules already in `style.css`. None of them need a build step.

Record which one you built in `MAKE_IT_YOURS.md`.

---

## 1. Single column

Everything in one narrow measure, stacked, scrolling top to bottom. Name and pitch at the top, sections in sequence below.

This is what the skeleton renders as today, so it is the only one of the four you can end up with by doing nothing — which is exactly why choosing it deliberately requires you to say so.

**What it is good at.** Reading. A single column with a sane measure is the most legible thing you can build, it is impossible to get wrong on a phone, and it puts your writing first. If the strongest thing you have is that you can write a clear sentence, this is the correct choice and the fanciest layout in the world will not beat it.

**What it costs.** It is the default look of the whole program. A reviewer will have seen it several times before yours. You are betting entirely on your content, so your content has to be good.

**The work.** Almost none structurally. Which means the differentiation has to come from your type, your spacing, and your accent — and those had better be considered.

---

## 2. Sidebar identity

A persistent left or right column holding your name, pitch, and links. The main column scrolls beside it. On a phone the sidebar collapses to a normal header and the page becomes a single column again.

**What it is good at.** Your name and your contact links stay on screen the entire time someone is reading your projects. For a page whose main job is to be the one URL on your resume, that is a real functional advantage rather than a decorative one.

**What it costs.** Two columns inside a narrow viewport is a squeeze. You have less horizontal room for prose, so the measure gets tight, and you have to actually handle the phone breakpoint rather than hoping.

**The work.** A grid with two tracks and a media query that drops to one. Watch the source order — the sidebar must come first in the HTML so it reads correctly in a screen reader and with CSS disabled, which the rubric checks.

---

## 3. Split hero

A full-width opening block with your name and pitch at display size, deliberately empty around it, then the rest of the page returns to a normal measure below the fold.

**What it is good at.** One clear moment. It gives the page a front door and it makes your one-line pitch impossible to skim past, which is useful if that sentence is genuinely good.

**What it costs.** It puts enormous weight on twelve words. If the pitch is vague, the hero magnifies the vagueness at 48 pixels. Do not choose this until the sentence is right. It also pushes your projects further down, and projects are the evidence.

**The work.** A full-bleed block that escapes the `.wrap` max-width, large type that scales down on narrow screens without overflowing, and restraint. The temptation here is animation. Resist it — the brief is explicit that the thing that is yours should be content, not motion.

---

## 4. Index / table

The page as a dense list. Projects as rows with the claim, the tools, and the year in aligned columns. Closer to a reference document than a brochure.

**What it is good at.** Density and scanning. A reader comparing six projects can do it without scrolling, and the aligned numbers in the claim column read as a body of evidence rather than a series of paragraphs. It signals a particular kind of confidence: here is the work, evaluate it.

**What it costs.** It is hostile when it is empty. With one project it looks like a spreadsheet with one row, so this is a poor choice for the weekend you build the site and possibly a very good one three projects later. Tables are also genuinely hard on phones.

**The work.** A real `<table>` with proper `<th>` scope attributes, or a grid that keeps its semantics. On narrow screens either let it scroll horizontally in a labelled container or reflow the rows into stacked blocks. Do not solve the phone problem by hiding columns — the claim is the column that matters and it is the first one people try to hide.

---

## If you want to do something else

Do something else. These four are a starting vocabulary, not a menu, and "I built something not on this list" is a completely acceptable answer in `MAKE_IT_YOURS.md`.

Two constraints hold regardless of what you build, because they are graded:

- It works on a phone without pinch-zooming.
- It scores 95 or higher on Lighthouse accessibility, which in practice means the skip link survives, the focus ring stays visible, your contrast is real, and your heading levels descend in order.
