# Manit Sagar — Portfolio Website

White + green portfolio inspired by the clean, creative feel of `manitsagar.vercel.app`. It is a static site and is ready for **Vercel**.

## What is included

- 3D-style hero scene with floating island artwork
- Scroll progress bar and reveal animations
- 3D tilt cards on desktop
- Parallax hero visual while scrolling
- Green/white responsive layout for mobile
- `Worked with` section for people, servers and communities
- All collaborator and project/service icons loaded from `portfolio-data.js`
- Contact form and Discord ticket links
- No admin status section, command console or slash commands

## Files

| File | Purpose |
|---|---|
| `index.html` | Complete website, styling and interactions |
| `links.js` | **Edit links here** — Discord, email and download links |
| `portfolio-data.js` | **Edit names, logos, roles, project icons and collaborator links here** |
| `images/hero-island.png` | 3D hero artwork |
| `images/morphyz.png` | Green bot project artwork |
| `images/icons/` | Replace these SVG files with your own logos/icons, or update their paths in `portfolio-data.js` |
| `vercel.json` | Vercel settings |

## Add people you have worked with

Open `portfolio-data.js` and edit the `collaborators` list:

```js
{
  name: "Real person or server name",
  role: "Creator / project partner",
  detail: "What you worked on together",
  icon: "images/icons/my-logo.svg",
  url: "https://example.com"
}
```

- `name`: person, creator, server or brand name
- `role`: short label shown above the name
- `detail`: one-line description
- `icon`: local image path; SVG, PNG or JPG works
- `url`: optional; leave it empty if there is no public link

Duplicate an object to add more cards. The placeholder cards are intentionally editable and do not claim real collaborations until you replace them.

## Change service and project icons

In the same `portfolio-data.js` file:

```js
serviceIcons: {
  mod: "images/icons/mod.svg",
  plugin: "images/icons/plugin.svg",
  bot: "images/icons/bot.svg",
  server: "images/icons/server.svg"
},

projectIcons: {
  morphyz: "images/icons/morphyz.svg",
  elementalStaffs: "images/icons/elemental-staffs.svg",
  pulseBoost: "images/icons/pulseboost.svg",
  servers: "images/icons/server-project.svg"
}
```

To use your own logo, put it in `images/icons/` and replace the path. You can also overwrite an existing SVG file while keeping its filename.

## Edit links and downloads

Open `links.js`, change the text inside the quotes, save, and redeploy:

```js
morphyzSupport: "https://discord.gg/4sHbfTXdkD",
morphyzSite: "https://morphyz.vercel.app",
freelancingServer: "https://discord.gg/23zy9Bj6cy",
email: "sagarmmanit@gmail.com",
elementalStaffsDownload: "", // paste the download link here later
pulseBoostDownload: "",       // paste the download link here later
```

The download links are intentionally empty. The site shows `Link coming soon` until you add a URL.

## Contact form

The form sends through FormSubmit to the email in `links.js`. The first submission may require clicking the activation link FormSubmit sends to that inbox. Discord tickets remain the recommended way to approach for work; the site does not advertise DMs.

## Deploy on Vercel

1. Go to <https://vercel.com/new> and log in.
2. Import the GitHub repository, or drag the `manitsagar-portfolio` folder into Vercel if your dashboard supports drag and drop.
3. Choose **Other** / static site if a framework is requested.
4. Deploy.

No build command or environment variables are required.

## Pricing note

The website says: `First 2 amendments free; after that ₹20 per amendment.` Edit the pricing note in `index.html` if this changes.
