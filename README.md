# IEEE at UC Santa Cruz Website

The website for the IEEE Student Branch at UC Santa Cruz.

**Live site:** https://josuenav2005.github.io/IEEE-Website-/

## Before you change anything

You're free to change anything on this site, as long as you follow these rules:

1. **Check with one of the chairs or the webmaster first.** Tell them what you want to change and why, before you start.
2. **Comment what you changed.** Leave a short comment in the code next to your change, so the next person understands it. For example:
   ```html
   <!-- Added the Spring 2027 officers (Jane Doe, Nov 2026) -->
   ```
3. **Write a clear commit message** that says what you changed, like `Add Spring 2027 officers to team page`, not `update`.
4. **Check it on a phone** (or a narrow browser window) before you push. Most students open the site on their phone.

Pushing to the `main` branch updates the live site within a few minutes. Anything you push goes public right away, so double-check first.

## How the site is organized

| File | What it is |
|---|---|
| `index.html` | Home page: Welcome Banner, About Us, Connect With Us, Events |
| `team.html` | Officers page (flip cards) |
| `projects.html` | Projects page (Coming Soon for now) |
| `style.css` | Styles for every page. A table of contents is at the top |
| `script.js` | Everything that moves: slider, menus, animations, event cards. An overview is at the top |
| `assets/img/` | Photos and logos |

Each file has comments explaining its sections. Start there when you're looking for something.

**The nav bar and footer are copied into all three pages.** If you change a link or some text in one of them, change it in `index.html`, `team.html` and `projects.html`.

## Common changes

- **Add or update an officer:** in `team.html`, copy a whole `team-card` block and edit it. The comment above the cards lists everything to change. The name appears twice: on the front and the back of the card.
- **Add an event:** add it to the club Google Calendar (`ieeeucsc26@gmail.com`). The next 3 upcoming events show up on the home page automatically. You don't need to touch the code.
- **Add a photo to the About Us slider:** in `index.html`, add an `<img>` to the slider *and* one more dot button. The comment above the slider explains it.
- **Change the banner photo:** replace `assets/img/welcome-banner.jpg` with a new photo of the same name.
- **Change the club colors:** edit the 5 colors at the top of `style.css`. The whole site updates.

## Important things to know

- **Image file names must be all lowercase, with no spaces** (`spring-social.jpg`, not `Spring Social.JPG`). The live site treats `Logo.png` and `logo.png` as different files, so a picture can work on your computer and break online.
- **Keep photos small.** Resize them to about 1600px wide and under 500 KB before adding them, or the site gets slow on phones.
- **Don't delete the Google API key** in `script.js` (`GOOGLE_API_KEY`). The Upcoming Events cards need it. It's meant to be visible, because it only works from the club website.
- **The Upcoming Events cards won't load if you open the HTML file straight from your computer.** That's expected, since the key only works on the live site. Check them on the live site instead.
- **If the site moves to a new address** (a custom domain, say), add the new address to the API key's allowed websites in the Google Cloud Console. Otherwise the event cards stop loading.
- **Update the copyright year** in the footer of all three pages each January.

## How the Upcoming Events cards work

The cards on the home page show the next 3 events from the club's public Google Calendar. For each event they show the title, date and time, location, and the start of the description, and they link to the event in Google Calendar. If there are no upcoming events, the section says so and points people to the full calendar.

The setup is already done. You only need these steps if it ever has to be redone:

1. **Make the calendar public.** In Google Calendar, open the club calendar's *Settings and sharing* → *Access permissions for events* → check **Make available to public** and choose **See all event details**.
2. **Create an API key.** In [console.cloud.google.com](https://console.cloud.google.com), enable the **Google Calendar API** (*APIs & Services* → *Library*), then go to *Credentials* → *Create credentials* → **API key**.
3. **Restrict the key.** Under *Application restrictions* choose **Websites** and add `https://josuenav2005.github.io/*`. Under *API restrictions* choose **Restrict key** and select only **Google Calendar API**.
4. **Paste the key** into `GOOGLE_API_KEY` in `script.js`.
