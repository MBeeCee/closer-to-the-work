[README.md](https://github.com/user-attachments/files/35563822/README.md)
# Closer to the Work — book website

The whole site is one file: `index.html`. No build step, no dependencies, nothing to install.
Fonts load from Google Fonts; everything else is in that single file.

---

## Part 1 — Put it online (about 10 minutes)

### 1. Create a GitHub account
Go to **github.com** and sign up. Free. Remember the username you choose — it becomes part of
your web address.

### 2. Create a repository
- Click the **+** in the top-right → **New repository**
- **Repository name:** `closer-to-the-work`
- Set it to **Public** (GitHub Pages is free only for public repositories)
- Click **Create repository**

### 3. Upload the file
- On the new repository page, click **uploading an existing file**
- Drag `index.html` in
- Click **Commit changes**

### 4. Turn on GitHub Pages
- Click **Settings** (top of the repository)
- In the left sidebar, click **Pages**
- Under *Build and deployment* → *Source*, choose **Deploy from a branch**
- Branch: **main**, folder: **/ (root)** → **Save**

Wait about a minute, then reload that page. It will show your live address:

```
https://YOUR-USERNAME.github.io/closer-to-the-work/
```

That's the site, live. Every time you upload a new `index.html`, the site updates within a minute.

### 5. (Optional) Use your own domain
If you buy a domain such as `closertothework.com`:

1. In **Settings → Pages → Custom domain**, type the domain and click **Save**.
2. At your domain registrar, add these DNS records:
   - Four **A** records for the bare domain pointing to `185.199.108.153`, `185.199.109.153`,
     `185.199.110.153`, `185.199.111.153`
   - One **CNAME** record for `www` pointing to `YOUR-USERNAME.github.io`
3. Back in Settings → Pages, tick **Enforce HTTPS** once it becomes available.

Free, including the HTTPS certificate. Only the domain itself costs money.

---

## Part 2 — Two things left to personalise

Nothing on the page reads as unfinished any more — the buy links, the contact form and all the
copy are real. Two optional improvements remain. Open `index.html` in any text editor and search
for these; both are marked with a comment in the file.

| Search for | What to do |
|---|---|
| `monogram` | The "MC" block in the About section. Swap in a real photo — the replacement `<img>` tag is written out as a comment right above it. |
| `og:url` | Your live address, so a proper preview appears when someone shares the link on WhatsApp, LinkedIn or X. Fill this in once GitHub gives you the address. |

### Adding your author photo
Upload the photo to the repository the same way you uploaded `index.html`, name it `author.jpg`,
then replace the monogram line with:

```html
<img src="author.jpg" alt="Manoj Cheruvathoor" style="border-radius:2px">
```

---

## Part 3 — The contact form

The form posts to your Formspree endpoint, `https://formspree.io/f/xaeozyyq`. No email address is
published anywhere on the site, so this form is the **only** route from the page to you.

Two things are worth knowing:

- **Test it once the site is live.** Formspree checks which domain a submission came from. Submit
  the form yourself from the real GitHub Pages address and confirm the enquiry reaches your inbox.
  Testing by opening the file on your own computer may not behave the same way.
- **The free tier allows 50 submissions a month.** If you outgrow it, Formspree has paid plans, and
  **Web3Forms** and **FormSubmit** are free alternatives that swap in the same way — change the one
  `action` address on the form.

The form also carries two hidden fields: `_subject`, which labels the email Formspree sends you so
enquiries are easy to spot, and `_gotcha`, a spam trap that bots fill in and people never see.

Formspree sends enquiries to the address on your Formspree account. That address never appears on
the page, which keeps it away from address-harvesting bots — the main reason to publish a form
rather than a `mailto:` link.

---

## What's on the page

Nav order, top to bottom:

1. **Hero** — title, the central claim, and a diagram of the book's opening story: a decision that
   could have been made in seconds, routed through two days of approvals
2. **The problem** — the argument in one paragraph, plus three published figures (McKinsey, BCG)
3. **The framework** — the four tiers, the five placement tests, the "a human owns every decision"
   rule, and the four-phase change plan
4. **Readers** — the three audiences
5. **Contents** — the full table of contents with page numbers
6. **Order** — buy buttons
7. **Consulting** — five engagements built on the framework
8. **Speaking** — three talks
9. **Author** — your biography from the book
10. **Contact** — form plus direct email

When endorsements come in, a praise section belongs between **Readers** and **Contents** — ask and
I'll add it back with the real quotes.

To remove a section entirely, delete from its `<section ...>` to the matching `</section>`.
The nav link for it is in the `<nav>` block near the top.

---

## Editing it later

You don't need any software. In GitHub, open `index.html`, click the **pencil** icon, make your
change, click **Commit changes**. The live site updates in about a minute.

Keep a copy of the file on your own computer before big edits — GitHub keeps every version, but a
local copy is faster to fall back on.

---

## Notes on the design

- Two typefaces: **Bricolage Grotesque** for headings, **Newsreader** for body text.
- The colour that marks decision stakes — pale for Tier 1 up to deep teal for Tier 4 — is the same
  ramp used in the tier table and the hero diagram. If you change one, change both.
- The red is used only for actions and the central claim. Using it elsewhere weakens it.
- The page works down to phone width, respects "reduce motion" settings, and is keyboard navigable.
