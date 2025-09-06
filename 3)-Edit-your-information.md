Edit your information

This section shows how to edit the main data files with your personal information.  
All examples below are in JSON (or CSV for publications).

---

## `about.json`

**Controls:** Name, tagline, typed words, socials, contacts, profile image.

```json
{
  "name": "Jane Doe",
  "tagline": "Researcher, educator, and designer",
  "typedItems": ["Educator", "Researcher", "Designer", "Advocate"],

  "text": "Short bio for the About section.",
  "roles": [
    { "role": "PhD Student", "institution": "Example University" },
    { "role": "Designer", "institution": "Example Lab" }
  ],

  "profileImage": "assets/img/profile-headshot.png",
  "profileImageAlt": "Jane Doe profile photo",

  "social": {
    "bluesky": "https://bsky.app/profile/example",
    "twitter": "https://twitter.com/example",
    "google_scholar": "https://scholar.google.com/",
    "github": "https://github.com/example",
    "linkedin": "https://www.linkedin.com/in/example/",
    "academia": "",
    "webofscience": "",
    "researchgate": ""
  },

  "contacts": [
    { "email": "jane@university.edu", "type": "academic" },
    { "email": "jane@company.org", "type": "industry" }
  ]
}
