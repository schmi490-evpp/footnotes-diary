# Footnotes — Foot & Ankle Diary

A responsive, one-file, local-first observation diary for a patient to record foot, heel and ankle symptoms and share a printed log with a physical therapist.

## Publish with GitHub Pages

1. Create a new GitHub repository called `footnotes-diary` (or a name of your choice). GitHub Free generally requires a public repository for Pages. **Only upload the website source, never your diary backup, PDF or CSV or a file containing a passphrase.**
2. Upload **index.html** at the repository root and commit it to `main`. The README is optional.
3. In the repository's **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, and save. Wait for the Pages deployment to finish.
4. Visit `https://YOUR-USERNAME.github.io/footnotes-diary/` (the exact link will appear in Pages settings). Enable HTTPS if needed. Set your own strong, unique passphrase on your phone. Bookmark the site.
5. Google Sites: use **Insert → Embed → By URL** and the Pages link, or better, add a button opening the diary in its own browser tab. Embedding may cause third-party storage blocking or separate storage; the top-level link is most reliable, particularly on phones.

Official GitHub Pages instructions: https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site

## How to log and share

- Each visit starts with the current local date/time (editable). Switch between the left and right feet and five surface views. Tap any spot, or select an approximate area by name. Mark multiple areas, adjust the circle sizes, and give each its own 0–10 score and sensations. Location names are suggestions and can be edited.
- Select the relevant activity, body position or movement, onset, footwear, possible earlier triggers, other symptoms, duration, afterward/relief and effect on activity. Write optional specific details; no lengthy typing is required.
- Save. Entries can be edited and deleted from My log. Filter by date or foot. Print / Save PDF produces a report including numbered maps and spot descriptions. CSV exports one row per spot, repeating the episode details for spreadsheet analysis. Send only through a private method you and your PT agree on.
- Back up frequently using **Privacy → Download backup**. The encrypted JSON can be imported with its original passphrase on another device. Restore replaces the existing diary on that device; back it up first.

## Privacy and limitations

The source page is a public static website if published to GitHub Pages. Each browser has its own separate encrypted local-storage vault; the site makes no external requests, has no analytics or backend, and cannot see or receive entries. Saved data is encrypted with Web Crypto AES-256-GCM; password-derived key uses PBKDF2-HMAC-SHA256 with a random 16-byte salt and 600,000 iterations. Each save uses a new random IV. A long unique passphrase is strongly recommended. The passphrase is never stored. While unlocked, your diary is readable on that device; use Lock or close/reload the tab before letting others use it. Anyone with the passphrase and stored data can access it, and changes to the website code by an untrusted party could compromise privacy. Use an account protected by MFA and review changes to your repository. This is not a clinical record service and has not undergone a formal security or HIPAA audit. It does not authenticate a patient's actual identity and other people can create separate diaries on their own browsers.

There is no automatic cross-device sync or passphrase recovery. Private/incognito mode, clearing browser site data, browser eviction and changing hosting domain may lose or separate entries. Open the direct URL rather than embedding if storage is blocked. Unencrypted PDF/CSV exports are sensitive: keep them private and do not commit them to GitHub. The surface drawings are schematic original illustrations, not diagnostic anatomy or copies of any supplied example. Your PT should interpret the observations.

## Local test

Serve this folder using `python -m http.server 8000` and open `http://localhost:8000`. The secure Web Crypto API works on HTTPS and localhost. No build process or dependencies are required.
