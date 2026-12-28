# Open maturomat

Practice site for the Croatian state graduation exam (državna matura). The site itself is in Croatian.

---

## About the repository

- This repository is a copy and extension of [jakovjj's matura_assistant](https://github.com/jakovjj/matura_assistant)
- This repo is all about giving free access to all the students to the previous matura exams

## What's inside

- Exams from 2015 to 2026 in 15 subjects
- A page for each subject with your statistics
- Timed simulations of the real exam, with your best result saved
- Progress is saved in your browser. Signing in with Google is optional and saves it to your account
- Light and dark theme

There are no subscriptions, and every feature is open to everyone.

## Running it locally

You need [Node.js](https://nodejs.org). There is nothing to install with npm. The exam images make the project large, so expect about 11 GB on disk.

```bash
git clone https://github.com/en1y/open-maturomat.git
cd open-maturomat/server
npm start
```

Then open <http://localhost:8080>.

## Settings

- The site itself doesn't need any settings but you can add .env variables by copying the example and setting the variables

- Run from the [server](../server/) folder `npm start`

## Project structure

| Folder | Contents |
| --- | --- |
| `server/` | The Node server and the site's HTML, CSS and JavaScript |
| `data/` | Exam lists, questions and answers used by the site |
| `files/` | Images of the exam questions and solutions |
| `ispiti/`, `predmeti/` | Generated pages for each exam and subject |
| `assets/` | Icons and subject photos |
| `content/` | Source text for the medical entrance exam |
| `scripts/` | Python scripts that build the data and the generated pages |
| `tests/` | Tests |
| `var/` | Local database and logs, created when the server runs and not in git |

- The site uses no framework: it is plain HTML, CSS and JavaScript, with SQLite

Rebuild the subject pages, exam pages and sitemap after changing the exam list (from `server/`):

- Original project: [jakovjj](https://github.com/jakovjj/matura_assistant)
- Exam materials: [NCVVO](https://www.ncvvo.hr/)
- Icons and photos: see [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md)

This is an unofficial project and is not connected to NCVVO.
