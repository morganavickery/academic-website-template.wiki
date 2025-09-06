# 2) What to edit (and where it shows up)

You’ll mostly edit small JSON/CSV files in `assets/data`.  
Images live in `assets/img`.

You usually don’t need to edit JavaScript or CSS.  
The site reads your data files and updates automatically.

---

## Files Overview

| File | What it controls | Key fields | Notes | Where it shows up |
|------|------------------|------------|-------|-------------------|
| `assets/data/about.json` | Your identity & About content | - Name, Tagline, Typed words, Bio<br>- Roles (title + institution)<br>- Profile image (file + alt text)<br>- Social links (optional)<br>- Contacts (email + label) | - Typed words animate on the hero<br>- Roles show as “Role — Institution”<br>- Social icons only show if URL is provided<br>- Contacts appear as labeled emails in nav | - Home hero (name, tagline, typed words)<br>- Left nav (headshot, social icons, contacts)<br>- About section (bio + roles) |
| `assets/data/research.json` | Research topic “chips” | - Topics (short phrases, e.g., “Learning Sciences”) | - Each topic renders as a rounded chip<br>- Keep short and scannable | Home → “What do I research?” |
| `assets/data/publications.json` | Featured publications (short home list) | - Citation (supports italics, links)<br>- Optional link (“Read now” button) | - Only for highlighted home list<br>- Full list lives in `database.csv` | Home → “Featured Publications” |
| `assets/data/database.csv` | Full publications database | - **Columns (must be exact):** date, authors, title, venue, link | - One publication per row<br>- Keep header exact<br>- Use full URLs in links | Publications page → `database.html` |
| `assets/data/projects.json` | Project tiles (Featured + Other) | - Icon (Bootstrap Icons)<br>- Title<br>- Short description<br>- Optional: bullets, role, principles, link | - Featured = top grid, Other = below<br>- Same render style; grouping controls placement<br>- If link provided → arrow button | Home → “Research Projects” |
| `assets/data/technologies.json` | Technologies / tools cards | - Title<br>- Role (e.g., “Designer”)<br>- Optional link (“Visit Site” button) | - Keep titles short<br>- Role is a one-liner<br>- Link is optional | Home → “Technologies” |
