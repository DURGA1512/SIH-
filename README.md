# Civicly — SIH25031

A responsive civic issue reporting and resolution prototype. It runs locally with no package installation or build step.

## Open in VS Code

1. Clone the repository into a short folder path such as `C:\SIH` (helps avoid Windows path length limits).
2. In VS Code, choose **File → Open Folder** and select the cloned `SIH-` folder.
3. Install the **Live Server** extension by Ritwick Dey if it is not already installed.
4. Open `index.html`, then click **Go Live** in the VS Code status bar. The site opens at a local address such as `http://127.0.0.1:5500`.

Alternatively, with Python installed, open the VS Code terminal in the project folder and run:

```powershell
py -m http.server 5500
```

Then open `http://localhost:5500` in your browser. Press `Ctrl+C` in the terminal to stop the server.

## Demo

- Choose Citizen, Admin, or Field Worker on the sign-in screen.
- Use any email and a password of at least six characters.
- Use the role selector in the portal header to explore each workspace.

The prototype includes a public landing page, role-based sign-in and registration, citizen complaint reporting and tracking, GPS location, nearby/community issue views, comments and upvotes, admin review and assignment, worker task updates, notifications, analytics, CSV export, and responsive layouts. Demo data is stored in browser local storage.

This is a front-end prototype. It does not include a server, real authentication, municipal integrations, map tiles, or persistent photo storage.
