# Hi, I'm Upasana Kelly Ajbani

I lead quality engineering for consumer streaming apps, and I build AI tools that help
teams ship faster without giving up quality.

I'm a Director of Global Quality Engineering at Paramount, working on the Pluto TV and
Paramount+ apps across Apple, Android, and Roku. I've spent 10+ years in consumer
software, starting as a test engineer at Sling TV.

## What I'm building

- **[Curbcut](https://github.com/CaseyKelly/curbcut)** (co-creator, in development): an
  open-source AI agent that finds WCAG 2.1 AA accessibility issues, explains them in plain
  language, and drafts code fixes that a person approves before a pull request opens. I
  built its evaluation system: a versioned 51-case dataset, an eval runner with automated
  scorers for the agent's fixes, and a sample site with seeded accessibility bugs that CI
  scans on every push. I also wrote the project's test strategy and shared schemas.
- **House Board** (co-creator with Casey Kelly, private, started Nov 2026): a shared home
  dashboard for a wall-mounted iPad and our phones, with our calendars, groceries, tasks and
  smart-home devices live on every device. I led most of the build with Claude Code as the
  coding agent, with every change reviewed by a person and gated by CI:
  - Google and iCloud (CalDAV) calendars in one agenda, with shared events shown once and
    cached events when a calendar can't be reached
  - An Apple Reminders sync endpoint, so groceries and tasks stay in step with our phones
  - Offline mode (an app-shell service worker) and a wall mode that keeps the iPad on and
    dims it at night
  - The Playwright suite that gates every pull request: keyboard-only and axe accessibility
    scans in light and dark mode at desktop and phone sizes, offline mode, live tests against
    a local Supabase (sign-in, access rules, two-device realtime sync), and a smoke test of
    every deploy

  Built with React, TypeScript, Supabase (row-level security, Realtime, Edge Functions) and
  Vercel. Every panel works by keyboard and screen reader.
- **Water Reminder**: a native iOS app I'm building in Xcode to learn iOS development. It
  sends hydration reminders every 30 minutes during the day.

## Highlights from my day job

- Built an AI QA agent that creates, debugs, and runs tests on lab devices, cutting a
  five-day workflow to two in early rollout
- Took a Beta Testing Portal from kickoff to production across six platforms
- Merged the Pluto TV and Paramount+ quality teams into one 130+ person organization
- Halved Apple release cycles, from 4–6 days to 2–3, with shift-left testing
- Built a CI/CD device lab that returns pull-request feedback in under 20 minutes

## Tools I work with

Appium · Selenium · Maestro · Playwright · axe-core · TypeScript · Java · JavaScript ·
Python · React · Supabase · Jenkins · Docker · GitHub

## Find me

[LinkedIn](https://www.linkedin.com/in/upasanaajbani)
