# 🔍 GitHub Profile Viewer

A lightweight, responsive web application that allows you to search for and view public GitHub user profiles. Simply type a username and see details such as the avatar, bio, number of repositories, followers, location, and more — all fetched live from the GitHub REST API.

This project is ideal for developers looking for a starter template, a demo of consuming external APIs with vanilla JavaScript, or a portfolio piece to showcase on GitHub Pages.

---

## 🖥️ Preview

![Desktop Screenshot](/img.png)

---

## 💡 Features

- 🔎 Lookup any GitHub username
- 📸 Displays avatar, name, login, bio, repository count, followers, and other profile details
- 📱 Responsive, mobile-friendly layout using Tailwind CSS
- 🚀 No build step required – plain HTML, CSS, and JavaScript

---

## 🛠 Technologies Used

- HTML5
- Tailwind CSS (via CDN)
- Vanilla JavaScript (ES6+)
- GitHub REST API

---

## 📁 Repository Description

This repo contains only three files:

- `index.html` – the main page
- `script.js` – JavaScript logic for fetching and rendering data
- `README.md` – project documentation

Feel free to fork or clone and customize it for your own use.

---

## 🚀 Running Locally

1. **Clone the repository**:
   ```bash
   git clone https://github.com/Richwell111/github-profile-viewer.git
   cd GitHub-Profile-Viewer
   ```
2. **Serve the files** (optional but recommended) using a simple HTTP server:
   ```bash
   # Python 3
   python -m http.server 8000

   # or Node.js
   npx http-server
   ```
3. Open `http://localhost:8000` in your browser and search for a GitHub user.

> Alternatively, you can open `index.html` directly in the browser, though some browsers may restrict `fetch` from file URLs.

---

## 📦 Deploying to GitHub

1. Create a new repository on GitHub (e.g. `GitHub-Profile-Viewer`).
2. Add the remote to your local project:
   ```bash
   git remote add origin https://github.com/Richwell111/github-profile-viewer.git
   ```
3. Push your code:
   ```bash
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git push -u origin main
   ```
4. (Optional) Enable GitHub Pages in the repository settings and set the source to the `main` branch root. Your app will then be available at `https://<your‑username>.github.io/GitHub-Profile-Viewer/`.

---

## 📣 Contribution & License

Feel free to open issues or pull requests. This project is released under the MIT License – see the LICENSE file for details.

Happy coding! 🎉
