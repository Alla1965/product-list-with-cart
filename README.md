# Notes — Personal Note-Taking App

[Live demo](https://note-taking-web-app-vinb.vercel.app/) · [Source code](https://github.com/Alla1965/note-taking-web-app)

Notes helps people keep project ideas, meeting notes, and checklists in one place. Users can group notes by topic, find a detail they remember from the text, and archive finished work without losing it.

## My role

I built the responsive interface in React and integrated Supabase for sign-in and note storage. I used React Router to give individual notes and filtered views their own URLs. On desktop, the note list and editor sit side by side. On smaller screens, the editor opens in a separate view to leave more room for writing.

## How it works

- **Write and organize.** Create, edit, or delete a note. Add multiple tags so the same note can appear under several topics.
- **Find a detail.** Filter by tag, then search titles, note text, and tags. Search also works in the archive.
- **Keep active work in focus.** Archive completed notes and restore them when a project resumes.
- **Customize the workspace.** Choose a color theme and a font for reading and writing.
- **Manage an account.** Sign in with Google or email and password, change a password, or request a password reset link.

## A closer look at search

Imagine you saved a supplier’s phone number in a note called “Launch checklist.” Select the launch tag, then type “supplier.” The app finds the note even if that word appears only in the body.

I built the search to narrow the list by tag first, then look for the search term within those results. It ignores capitalization and uses notes already loaded in the browser, so typing does not trigger a database request for every keystroke.

## Tech stack

| Area | Tools |
| --- | --- |
| Interface | React, JavaScript, Tailwind CSS |
| Navigation | React Router |
| Authentication and storage | Supabase Auth, PostgreSQL |
| Build and deployment | Vite, Vercel |

## Work with me

I’m available for freelance projects involving responsive React interfaces, search and filtering, and Supabase integration.

**Alla Savranska** · [Contact me on LinkedIn](https://www.linkedin.com/in/alla-savranska/) · [GitHub](https://github.com/Alla1965)

