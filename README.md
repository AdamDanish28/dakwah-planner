# Dakwah Planner

Keep track of your dakwah programmes (talks, hikes, iftars, usrah, qiyam, charity, sports and more) and make a poster for each one in seconds.

## Features
- **Programmes** with type, title, theme, status (Idea → Planning → Confirmed → Done / Cancelled), date, start and end time, a time note ("After Isyak"), venue, address, map link, speaker, person in charge, audience, fee, seats, registration link and contact.
- **Guided set-up for new programmes**: five short steps (Type → Name → When → Where & who → Review), one question each. Tap instead of type: type cards, title ideas, day chips ("This Fri 25 Dec"), start times based on prayer times ("After Isyak 9:00 PM"), how-long chips, audience chips, and venues and speakers you've used before. A live poster preview, a plain-English date summary with the Hijri date, a warning when another programme is on the same day, and a "Discard?" check before closing with unsaved work. "Full form" shows every field at once.
- **A ready checklist for each type** (for example the hiking list includes route, weather, transport, first aid and a safety briefing). Edit it, tick items off and add your own.
- **Budget** per programme, with a total.
- **After the programme**: attendance and a reflection on what went well and what to improve.
- **Overview**: the next programme with a countdown, open to-dos for the coming weeks, recent programmes waiting for attendance, coming up and ideas without a date.
- **Timeline**: every dated programme on one horizontal line, with month labels and a Today marker, plus a month calendar beside it. Tap a date on the calendar and a gold marker glides along the line to that programme, and its card pops up. Tap an empty date to plan a programme on that day. Previous/next and Today buttons; drag or swipe the line.
- **Idea bank**: 60 programme ideas in six categories (Education & SPM, Scholarship, Sarawak & Borneo, Business, UM & University Life, Spiritual & Community), each with details and target audience. Search, filter by category or audience, star the ones you like, hide the ones you don't, and add your own. **Plan it** opens the guided set-up at the date step, with the name, details and audience already filled in. Stars, hidden ideas and your own ideas sync with the rest of your data.
- **Planner AI**: tap the ✦ button for a chat that knows your programmes and idea bank. Ask it to pick and schedule programmes (in BM or English). Its suggestions come as cards you can add to the timeline in one tap, or edit first. It runs on Claude with your own Anthropic API key, which you create in the Claude Console (platform.claude.com → API keys); usage is billed to that Console account. The key is stored only in that browser, and isn't synced or included in backups. Each message sends your programme list and idea bank to Anthropic.
- **To-do dropdown**: on the Overview and under the Timeline, open checklist items sit in one folded panel, grouped by programme. Each group shows the title, date and days left once, with only the tasks underneath. On the Timeline, the programme you tap moves to the top of the list, and each card on the line shows how many tasks are done (✓ 2/6).
- **Programme reports**: Report tab → Write report. Fill in Penggerak, Pengintegrasi, Mt terlibat, Mad'u baru, CTA and the story, then add photos. A live preview shows your WhatsApp report format. Share sends the text and photos together; Copy gives you the text only. Your signature is saved once and reused on every report. Photos stay on the device.
- **Retro poster**: a cream-paper poster with a big arched title, a star ornament, an optional illustration (a line drawing on white blends into the paper), a quote with its source, and a QR code to the registration link. The new Crimson colour suits it, and every other palette works too.
- **Bahasa Melayu**: a language switch in the poster studio. It gives Malay dates (Khamis, 17 Disember 2026), "Percuma", "Daftar sini", and a BM caption style (📅 🕰️ 📍 💰, a closing line, then 🔗 Daftar di sini) with your own opening and closing lines.
- **Poster generator**: 4 styles (Classic, Arch, Photo, Bold), 7 colour sets, and 4 sizes (Instagram 4:5, square, story/WhatsApp status 9:16, A4 print). Optional Bismillah or your own Arabic line, Hijri date, your group's name and logo, an extra line, and a background photo. Download as PNG or share straight to WhatsApp or Instagram from your phone.
- **Announcement text**: a WhatsApp/Instagram caption with emojis, made from the programme details, ready to copy.
- **Calendar**: add to Google Calendar, or download an .ics file (with a reminder one day before).
- **Report**: programmes held per year, people reached, money spent, by type and by month, plus a CSV export.
- Works offline, has dark mode, and installs on your phone as an app.

## Live link
`https://adamdanish28.github.io/dakwah-planner/` once GitHub Pages is on:

1. On GitHub, open this repo → **Settings → Pages**
2. Under *Build and deployment*, choose **Deploy from a branch**, pick **main** and **/ (root)**, then **Save**
3. After about a minute the app is live. Open it on your phone and install it:
   - iPhone: Safari → Share → **Add to Home Screen**
   - Android: Chrome ⋮ → **Install app**

GitHub Pages on a private repository needs a paid GitHub plan (Pro). On a free account, make the repository public
(**Settings → General → Change visibility**). Your programme data is never in the repository: it stays on your devices
and in your own private Gist, so a public repo only shows the app's code.

## Sync between phone and laptop
Open **Connect sync** at the top and paste a GitHub key that only has the `gist` permission
(<https://github.com/settings/tokens/new?scopes=gist&description=Dakwah%20Planner%20sync>).
Your programmes are kept in one secret Gist (`dakwah-planner-data.json`). Poster background photos stay on the device where you added them; the logo syncs.

## Backup
**Settings → Export backup / Import backup** saves or loads a JSON copy of everything.
