# Updating the lab website with Claude

This guide is for lab members who want to change the website (add photos, a new member, a research topic, a video…)
**without any coding**. You describe what you want to Claude in plain language, Claude makes the change and shows you a
private preview, and you publish it with one button.

It covers everything, from connecting your accounts the first time to publishing a change.

> ### ⚠️ The one rule: do all your changes at once
>
> Every time a change is **published** (merged), Netlify rebuilds the live website, and these production builds use a
> **limited monthly credit**. Previews are **unlimited**.
>
> So collect everything you want to change (all the photos, all the text fixes), ask Claude for all of it in the same
> conversation, check it all in **one** preview, and publish **once**. Please don't publish one photo today and another
> tomorrow. If you remember something else before you've published, just tell Claude in the same conversation: it adds
> it to the same preview.

---

## Part 1: One-time setup

You only do this once.

### 1. Create a GitHub account

GitHub is where the website's files are stored. Sign up for free at <https://github.com/signup>. Use any e-mail
address; your OIST address is fine.

### 2. Get access to the website

Send your GitHub username to the website administrator (currently Johannes) and ask to be added to the website
repository. You'll get an e-mail from GitHub titled something like *"invited you to collaborate on
johannesnicolaus/luscombelab_website"*. Click **View invitation → Accept invitation**.

*For the administrator:* GitHub → the repository → **Settings → Collaborators → Add people** → enter their username →
role **Write**.

### 3. Have a Claude account that includes Claude Code

You need a Claude account (<https://claude.ai>) on a plan that includes **Claude Code** (for example Pro or Max, or a
Team/Enterprise seat with Claude Code switched on). If you're not sure, open <https://claude.ai/code>: if it lets you
start a session, you're set.

### 4. Connect GitHub to Claude

Open <https://claude.ai/connect-github> and follow the steps to sign in with your GitHub account and allow Claude to
access it. The Claude GitHub app is already installed on the website repository, so you don't need to install anything
else.

---

## Part 2: Making changes

### 5. Start a session

1. Go to <https://claude.ai/code> (on a computer, or in the Claude app on your phone).
2. When asked for a repository, choose **johannesnicolaus/luscombelab_website**.
3. Type what you want in the message box.

Claude already knows how this website works: the instructions are in the `CLAUDE.md` file in the repository, so you
don't need to explain any technical details.

### 6. Say what you want, all in one go

Write it the way you'd tell a colleague. For example:

> Add these 5 photos as a new album called "Lab retreat 2027", dated 14 March 2027.
> Also change my title on the People page to "Staff Scientist", and add the attached video to the Planktons page with
> the title "Oikopleura feeding".

Tips:

- **Photos:** drag them into the message box, or use the 📎 / + button. Send them **in the same message** as your
  request, and wait until Claude has finished replying before sending more. Photos sent while Claude is still working
  sometimes don't arrive; if Claude says it can't find one, just send it again.
- **Videos:** attach them in the chat the same way. Claude shrinks them for the web. Big files (over ~50 MB) may not
  upload; if so, trim the video on your phone first, or export it at 720p. Google Drive links only work for files
  under 10 MB.
- **Dates and names:** give the date of an event, and say who is in a photo only if you want them named.
- **Both languages:** Claude updates the Japanese version too. You can write in English or Japanese.
- Claude may ask you questions, or *"Is there anything else you'd like to change?"*. This is the moment to add
  everything else.

### 7. Claude opens a "pull request"

When it's done, Claude gives you a link like
`https://github.com/johannesnicolaus/luscombelab_website/pull/12`. A *pull request* is a proposed change: **nothing is
public yet**.

---

## Part 3: Checking and publishing

### 8. Check the Deploy Preview

1. Open the pull request link.
2. After 1–3 minutes, a comment from **netlify[bot]** appears: **"✅ Deploy Preview for luscombelab ready!"**.
   If it says the preview is still building, wait a minute and refresh the page.
3. In that comment, click the **Deploy Preview** link (it looks like
   `https://deploy-preview-12--luscombelab.netlify.app`). This is a private copy of the website with your changes.
4. Check every page you changed:
   - in **English and Japanese** (日本語 switch at the end of the menu);
   - on a **phone** too if you can (the comment has a QR code you can scan);
   - photos and videos: do they show and play, and are they in the right place?
5. Anything wrong? Go back to your Claude conversation and say what to fix. Claude updates the same pull request, and
   the preview rebuilds by itself (refresh after a minute or two). Check again. Previews are free, so repeat as often
   as you need.

### 9. Publish

When everything looks right:

1. Go back to the pull request page on GitHub.
2. Scroll to the bottom and click **Merge pull request**, then **Confirm merge**.
3. The live website (<https://luscombelab.netlify.app>) updates within a few minutes. Have a quick look.

That's it. Remember: one merge = one production build from the limited credit, so merge once per batch of changes.

---

## Troubleshooting

| What you see | What to do |
|---|---|
| The Netlify comment says **"Deploy Preview failed"** (❌) | Tell Claude in the same conversation; it can read the error and fix it. Don't merge. |
| The **Merge pull request** button is grey or says it can't merge | Tell Claude (it may need to update the branch), or ask the administrator: the pull request may need their approval. |
| Claude says it can't access the repository | Reconnect GitHub at <https://claude.ai/connect-github>, check you accepted the invitation (step 2), then start a new session. |
| Claude says a photo or video didn't arrive | Send it again in a new message, after Claude has finished replying. |
| You merged by mistake | Don't worry: tell Claude (or the administrator) what to undo. It will be fixed with another pull request. |

## The other way: the website editor

There is also a form-based editor at <https://luscombelab.netlify.app/admin/> (sign in with GitHub). It's handy for
a quick text fix, but **every time you save there, the change goes live immediately and uses a production build**.
For anything more than one small edit, use Claude and publish everything at once.

## For the administrator

- **Who uses build credit:** every merge into `main`, every save in the website editor, and the weekly publication
  update (only on weeks when the publication list changed). Deploy Previews don't. Changes that only touch
  `CLAUDE.md`, `README.md` or `docs/` don't trigger a build (see `ignore` in `netlify.toml`).
- **Optional safety net:** GitHub → **Settings → Branches → Add rule** for `main` → *Require a pull request before
  merging* with *Require approvals: 1*. Lab members can then only publish after you approve.
- Claude's working rules are in `CLAUDE.md` at the top of the repository. Edit that file to change how Claude handles
  requests for everyone.
- Technical setup (Netlify, contact form, editor login, publications) is in `docs/SETUP.md`.
