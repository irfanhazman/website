# irfanhazman.com (2021 portfolio)

My first personal website, built in 2021 while I was studying for a Diploma in Infocomm and Security Management at Republic Polytechnic and interning in information security at Far East Organization. It collects my early cybersecurity projects and write-ups.

This repo is an archived snapshot. For my current work in C++ networking, Linux and cloud, see my [GitHub profile](https://github.com/irfanhazman) and [LinkedIn](https://www.linkedin.com/in/irfan-hazman/).

## What's inside

| Page | What it covers |
| --- | --- |
| `index.html` | Home page, introduction and contact links |
| `About-Me.html` | My background and skills at the time |
| `My-Projects.html` | Overview of my polytechnic projects |
| `ConScan.html` | Write-up of ConScan, a graphical interface that runs Anchore Engine, Docker Bench for Security and Hadolint against containers and turns the results into one security report for administrators |
| `PhishingSite.html` | Security awareness write-up on why attackers favour phishing and how phishing pages manipulate form elements, written for education |
| `Coming-Soon.html` | Placeholder page |

## Built with

- [Nicepage](https://nicepage.com/) website builder, which generated the HTML, CSS and JavaScript (`nicepage.css`, `nicepage.js`)
- jQuery 1.9.1, bundled by Nicepage
- GitHub Pages, with the custom domain set in `CNAME`

## Run it locally

No build step. Clone the repo and open `index.html` in a browser:

```bash
git clone https://github.com/irfanhazman/website.git
cd website
open index.html   # macOS; on Windows, double-click index.html
```

## Notes

- `project.zip` holds the original Nicepage template export the site was built from.
- The jQuery version is from 2021 and is out of date. The site is static and has no forms that send data anywhere, but I would update it before reusing any of this code.
