# Nova — Autonomous Personal Assistant Agent App

A full click-through React prototype of the 15-screen app flow: splash → onboarding →
login → dashboard → give a command → Nova understands it → plans it → executes it live →
shows results → books it → completes it → logs it → notifies you → and lets you manage
your profile and get support.

This is a **frontend prototype** — there's no real backend, flight search, or payment
processing. State (the task command, the plan, live execution progress, results, and
history) is simulated in React so the whole flow is genuinely clickable end to end.

## Requirements

- [Node.js](https://nodejs.org) 18 or newer
- npm (comes with Node)

## Run it locally

```bash
npm install
npm run dev
```

Then open the URL Vite prints (usually **http://localhost:5173**).

## Other scripts

```bash
npm run build     # production build, output to /dist
npm run preview   # preview the production build locally
npm run lint      # lint the codebase with oxlint
```

## Project structure

```
src/
  main.jsx                 # entry point, wraps the app in BrowserRouter
  App.jsx                  # all routes, wrapped in the phone frame + TaskProvider
  index.css                # design tokens (colors, type, spacing) + shared UI classes
  context/
    TaskContext.jsx        # simulated shared state: command, plan, results, history
  components/
    PhoneFrame.jsx         # phone-shaped shell + status bar used on every screen
    BackRow.jsx             # back button used on stacked (non-tab) screens
    BottomNav.jsx           # Home / History / Profile tab bar
  pages/
    Splash.jsx
    Onboarding.jsx
    Login.jsx
    Dashboard.jsx
    NewTask.jsx             # voice/text command input
    TaskUnderstanding.jsx   # Nova reflects back what it understood
    TaskPlanning.jsx        # step-by-step plan breakdown
    Execution.jsx           # live, auto-animating step progress
    Results.jsx             # best option + recommendation
    Booking.jsx             # confirm & pay
    TaskCompleted.jsx       # final summary
    History.jsx             # action log / past tasks
    Notifications.jsx
    Profile.jsx
    HelpSupport.jsx
```

## Flow map

```
Splash → Onboarding → Login → Dashboard → Give Command → Understand
  → Plan → Execute (live) → Results → Confirm Booking → Task Completed
  → History / Notifications / Profile / Support
```

The Dashboard, History, and Profile screens share a bottom tab bar; every other screen
is a step in the task flow with a back button.

## Customizing

- **Colors / type**: edit the CSS variables at the top of `src/index.css`.
- **Mock task data**: edit `src/context/TaskContext.jsx` (the default command, plan
  steps, flight/hotel result, and seeded history).
- **Add a real backend**: replace the state updates in `TaskContext.jsx` with API calls
  (e.g. call your own agent/orchestration API from `NewTask.jsx` and `Execution.jsx`
  instead of the simulated timers).

## Deploying

This is a static Vite app — `npm run build` produces a `dist/` folder you can deploy to
Vercel, Netlify, GitHub Pages, or any static host.
