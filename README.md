# Healthkin

**Your health reports, explained. See what changed. Know what matters.**

Healthkin is a planned open-source app that helps people and families understand their lab reports. You add a report from any lab. Healthkin checks each value against its normal range, compares it with your earlier reports, and tells you in plain words what changed and what to do next.

> **Status: design stage, December 2026.** The research, product decisions, user flows and a first draft of the screens are done. There is no app code in this repository yet. This document explains what is being built and why.

> **Not medical advice.** Healthkin does not diagnose, and it does not replace a doctor. Its rules and limits have not been medically reviewed yet, and they must be before anyone uses it for real results.

## The problem

A lab report is a page of numbers, units and ranges. It rarely says which numbers deserve attention, whether a change since last time is real, or what it means for the person reading it.

- In a study of 1,817 adults, an estimated 77% of people with higher health literacy and number skills could spot an out-of-range blood sugar (HbA1c) result. With lower skills, it was only 38%. [[1]](#sources)
- In interviews with 95 patients in Houston, USA, 63% got no explanation with their online test result, and 46% searched the internet to understand it. [[2]](#sources)
- In 18 countries, home to about half the world's population, people get five minutes or less with a primary care doctor. [[3]](#sources)

Families feel this most. Often one person looks after the reports of parents and grandparents. Those reports come from different labs, as PDFs, photos and paper, and old ones get lost.

## Who it is for

- **Health companions:** people who look after a family member's reports.
- **Patients:** including older people who are not confident with apps or medical words.
- **Self-trackers:** people who follow their own results over time.

The first version is planned in English and designed with families in India in mind.

## How it will work

1. **Add a report** from any lab, as a PDF or a photo.
2. **AI reads it** and picks out each test, value, unit and normal range.
3. **Fixed rules check it.** Each value is compared with its normal range first, then with earlier reports.
4. **AI explains it** in plain words. AI never decides how serious a result is; the rules do.

Each value gets one of five results:

| Result | What it means | What the app suggests |
|---|---|---|
| **Normal** | Inside the normal range | Nothing to do |
| **Minor change** | Slightly outside the range | A lifestyle tip for that test and a date to retest; a doctor is optional |
| **Serious change** | Far outside the range | See a doctor soon |
| **Urgent** | At a level that can't wait | Get care today |
| **Can't tell** | The value, unit or range is missing or unreadable | The app says so and does not guess |

## What is planned

- Reports from any lab, kept in one place
- A short summary of each report, starting with what changed
- A graph for every test, drawn to scale, with real dates and the normal range shown
- Separate health records for each family member, shared by invitation
- A way for a parent to take over their own record
- A choice between a suggested doctor and your own

## Design principles

1. **Change first, numbers second.** Start with what changed and whether it matters.
2. **Calm by default.** Only results that need attention should look urgent.
3. **Plain words, honest limits.** Say what the app knows and when only a doctor can say.
4. **Effort belongs to the app.** It does the sorting, matching and comparing.
5. **The doctor is a partner, never a sales target.** Alerts about serious results are never paywalled.

## Where the project is

- [x] Problem research
- [x] Review of nine existing products
- [x] Product decisions, information architecture and user flows
- [x] First draft of the screens
- [ ] Final visual design
- [ ] Testing with users
- [ ] Medical review of the rules and limits by a clinician
- [ ] Working web app
- [ ] First public release

## Why open source

A tool that tells people whether a health result matters should be open to checking. The aim is for anyone to be able to read the rules, question them and improve them, and for other people to use the work in their own language or country.

## Get involved

The project is at an early stage, and feedback is the most useful help right now. Please [open an issue](https://github.com/pronoy06/healthkin/issues) if you:

- are a doctor, nurse or lab professional who can comment on the approach
- look after a family member's reports and want to share what is hard about it
- are a developer or designer who would like to help build it

**Please never post real health reports or personal health details in an issue.** Issues are public.

## Who is behind it

Healthkin is designed by [Pronoy Sharma](https://github.com/pronoy06), a product designer with an engineering background. Claude, Anthropic's AI model, has helped with research, documentation and design drafts.

## Licence

Released under the [MIT License](LICENSE).

## Sources

1. Zikmund-Fisher BJ, Exe NL, Witteman HO. Numeracy and literacy independently predict patients' ability to identify out-of-range test results. *J Med Internet Res*, 2014. [doi:10.2196/jmir.3241](https://doi.org/10.2196/jmir.3241)
2. Giardina TD, et al. Patient perceptions of receiving test results via online portals: a mixed-methods study. *J Am Med Inform Assoc*, 2018. [doi:10.1093/jamia/ocx140](https://doi.org/10.1093/jamia/ocx140)
3. Irving G, et al. International variations in primary care physician consultation time: a systematic review of 67 countries. *BMJ Open*, 2017. [doi:10.1136/bmjopen-2017-017902](https://doi.org/10.1136/bmjopen-2017-017902)
