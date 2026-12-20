# Pipeline: a job-search tracker built around outreach

Pipeline helps fresh graduates see which job-search channel actually gets replies. Log each application, get a follow-up flag when one goes quiet, and compare reply rates across cold email, referrals, LinkedIn, campus and job portals.

**Live product:** [(https://swastika-jobseekerpipeline.netlify.app/app/)]


**Product case study:** [https://swastika-pipeline-case-study.netlify.app)] 

![Pipeline screenshot]
(<img width="1897" height="870" alt="Screenshot (72)" src="https://github.com/user-attachments/assets/60080195-fb5f-46cd-a1f1-6d483b4da155" />
) 
(<img width="1895" height="874" alt="Screenshot (73)" src="https://github.com/user-attachments/assets/f0fb897d-3c45-41da-b758-cc7e531aadb8" />
)

## Why I built it

Urban youth unemployment in India is much higher than the overall rate, and many graduates apply across several channels without knowing which one works. I built this MVP to test one question: does seeing reply rates by channel change how people search? The full problem framing, competitor analysis, prioritization and validation plan are in the case study.

## Features

- Kanban-style board with five stages: Applied, Replied / OA, Interview, Offer, Rejected
- Follow-up flag when an application has been in "Applied" for 7 days
- Reply rate by source, with a "best channel so far" line once a source has 3 applications
- No sign-up. Data stays in your browser (localStorage)
- Works on mobile and in light or dark mode

## Tech

Plain HTML, CSS and JavaScript in a single file per page. No build step and no backend.

## Project structure

```
index.html        Case study page
app/index.html    The Pipeline product
```

## Run locally

```
npx serve .
```

Then open the printed URL. You can also open `index.html` directly in a browser.

## Deploy

Push the repo to GitHub, import it in Vercel, choose "Other" as the framework preset and leave the build command empty.

## Known limitations

- Data is stored only in your browser, so it does not sync across devices and is lost if you clear site data
- Reply rates on very few applications can mislead
- No export yet

## Roadmap

Planned next, in priority order (see the case study for the reasoning): CSV export and backup, follow-up reminders by email or WhatsApp, cold-email templates with send logging.

## Status

MVP. User interviews and a pilot are in progress. Results will be added to the case study.

## Author

Swastika Chakraborty · [GitHub](https://github.com/Swastikagh) · [LinkedIn]([your-linkedin-url](https://www.linkedin.com/in/swastika-chakraborty-603314284/))
