# The Intern's Guide to Deploying with GitHub Pages: A Mentor's Playbook

Welcome to the team! As your DevOps mentor, I’ve put together this comprehensive, step-by-step guide to help you build, deploy, and host your first static website using GitHub Pages. 

This guide is designed to help you complete the task independently before the **10:00 PM deadline**, debug issues like a pro, and master the concepts so you can ace any interview questions about web hosting and deployment.

---

## Table of Contents
1. [Phase 1: Code Creation & Local Setup](#phase-1-code-creation--local-setup)
2. [Phase 2: Version Control & GitHub Upload](#phase-2-version-control--github-upload)
3. [Phase 3: Deploying to GitHub Pages](#phase-3-deploying-to-github-pages)
4. [Phase 4: Deployment Verification](#phase-4-deployment-verification)
5. [Phase 5: Styling & Customization](#phase-5-styling--customization)
6. [Phase 6: Interview Q&A Preparation](#phase-6-interview-qa-preparation)
7. [Phase 7: Project README.md Template](#phase-7-project-readmemd-template)
8. [Mentor Troubleshooting & Debugging Tips](#mentor-troubleshooting--debugging-tips)

---

## Phase 1: Code Creation & Local Setup

Before we push code to the cloud, we need to create it locally. Let's start with a clean, semantic HTML foundation.

### Step 1: Create your project directory
1. Open your terminal (or Command Prompt / PowerShell on Windows).
2. Create a new folder for your project and navigate into it:
   ```bash
   mkdir my-static-website
   cd my-static-website
   ```

### Step 2: Create `index.html`
Create a file named **exactly** `index.html` in this folder.
> **Why `index.html`?** Web servers are configured by default to search for a file named `index.html` to serve as the homepage when a visitor hits your root URL.

Open the file in your code editor (e.g., VS Code) and paste the following basic HTML5 structure:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My First GitHub Pages Site</title>
    <!-- We will link our CSS file here in Phase 5 -->
</head>
<body>
    <header>
        <nav>
            <h1>My Digital Space</h1>
        </nav>
    </header>

    <main>
        <section class="hero">
            <h2>Welcome to My Deployed Website!</h2>
            <p>This page is hosted completely free on GitHub Pages. I am learning how to deploy and manage web assets using version control.</p>
        </section>

        <section class="details">
            <h3>Key Information</h3>
            <ul>
                <li><strong>Deadline:</strong> Today at 10:00 PM</li>
                <li><strong>Hosting Provider:</strong> GitHub Pages</li>
                <li><strong>Deployment Type:</strong> Static Hosting</li>
            </ul>
        </section>
    </main>

    <footer>
        <p>&copy; 2026 - Built with care by an aspiring DevOps Engineer</p>
    </footer>
</body>
</html>
```

---

## Phase 2: Version Control & GitHub Upload

Now that we have code, we need to put it under Git version control and push it to a remote repository on GitHub.

### Step 1: Initialize Git Locally
In your terminal, inside the `my-static-website` directory, run:
```bash
# 1. Initialize a new local Git repository
git init

# 2. Stage your index.html file to be committed
git add index.html

# 3. Commit the staged file with a descriptive message
git commit -m "initial: create basic index.html"

# 4. Rename the default branch to 'main' (standard practice)
git branch -M main
```

### Step 2: Create a Repository on GitHub
1. Open your web browser and go to [github.com](https://github.com).
2. Log in and click the **"+"** icon in the top-right corner, then select **New repository**.
3. Fill out the form:
   - **Repository name:** `my-static-website` (or any name you prefer).
   - **Public/Private:** Must be **Public** (GitHub Pages is free for public repositories; private repositories require a paid GitHub Pro subscription).
   - **Initialize repository with:** Leave "Add a README file", "Add .gitignore", and "Choose a license" **unchecked** (we already created our repository locally).
4. Click **Create repository**.

### Step 3: Link Local Repository to GitHub and Push
On the page that loads, locate the section titled **"…or push an existing repository from the command line"**. Copy and run those commands in your local terminal:

```bash
# Link your local repository to the remote one on GitHub (replace with your URL)
git remote add origin https://github.com/YOUR-USERNAME/my-static-website.git

# Push your 'main' branch to the remote repository
git push -u origin main
```
*Note: If prompted, authenticate using your GitHub credentials or a Personal Access Token (PAT).*

---

## Phase 3: Deploying to GitHub Pages

GitHub Pages doesn't automatically enable itself; you need to tell GitHub which branch and folder to host.

### Step-by-Step Enablement:
1. On GitHub, navigate to your main repository page (`https://github.com/YOUR-USERNAME/my-static-website`).
2. Click on the **Settings** tab (located in the top menu bar of your repository).
3. In the left-hand sidebar under the "Code and automation" section, click on **Pages**.
4. Under the **Build and deployment** section:
   - **Source:** Ensure it is set to **Deploy from a branch**.
   - **Branch:** Click the dropdown menu that currently says `None`, select **`main`**.
   - **Folder:** Keep the dropdown next to the branch set to **`/ (root)`**.
5. Click the **Save** button.

```mermaid
graph TD
    A[Go to Repo Settings] --> B[Click "Pages" in Sidebar]
    B --> C[Set Source to "Deploy from a branch"]
    C --> D[Select "main" branch & "/ root" folder]
    D --> E[Click "Save"]
    E --> F[Deployment Pipeline Starts]
```

---

## Phase 4: Deployment Verification

Once you click **Save**, GitHub initiates a background automated workflow (using GitHub Actions) to compile and host your files.

### Step 1: Track the Progress
1. Click the **Actions** tab at the top of your repository.
2. You will see a run named **"pages-build-deployment"** with a yellow spinning circle, indicating it's building.
3. Wait about 30 to 60 seconds. Once the run shows a green checkmark (`pages-build-deployment` completed), your website is live!

### Step 2: Retrieve Your Live Link
1. Go back to **Settings** → **Pages**.
2. Look at the top of the Pages screen. You will see a green banner that states:
   > **"Your site is live at https://YOUR-USERNAME.github.io/my-static-website/"**
3. Click the URL in that banner to open your website in a new tab!

---

## Phase 5: Styling & Customization

A plain HTML page works, but to impress our stakeholders, we need CSS to provide visual style, layout, and personality.

### Step 1: Create the CSS File
Locally, create a file named `style.css` in the same directory as your `index.html`.

Let's apply some professional, modern styles utilizing a cohesive dark/glassmorphic palette, responsive layout, custom typography, and hover micro-animations:

```css
/* Custom Font Import */
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap');

/* CSS Variables for Clean Theme Control */
:root {
    --bg-color: #0f172a;
    --card-bg: rgba(30, 41, 59, 0.7);
    --text-primary: #f8fafc;
    --text-secondary: #94a3b8;
    --accent-color: #38bdf8;
    --accent-hover: #0ea5e9;
    --border-color: rgba(255, 255, 255, 0.1);
}

/* Base Styles */
* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

body {
    font-family: 'Inter', sans-serif;
    background-color: var(--bg-color);
    color: var(--text-primary);
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    line-height: 1.6;
}

/* Header & Navigation */
header {
    background-color: rgba(15, 23, 42, 0.8);
    backdrop-filter: blur(10px);
    border-bottom: 1px solid var(--border-color);
    position: sticky;
    top: 0;
    z-index: 10;
}

nav {
    max-width: 1000px;
    margin: 0 auto;
    padding: 1.5rem 2rem;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

nav h1 {
    font-size: 1.5rem;
    font-weight: 700;
    background: linear-gradient(to right, #38bdf8, #818cf8);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
}

/* Main Layout */
main {
    max-width: 800px;
    width: 100%;
    margin: 3rem auto;
    padding: 0 2rem;
    flex-grow: 1;
}

/* Content Blocks with Premium Aesthetics */
.hero {
    margin-bottom: 3rem;
    text-align: center;
}

.hero h2 {
    font-size: 2.5rem;
    margin-bottom: 1rem;
    font-weight: 700;
}

.hero p {
    color: var(--text-secondary);
    font-size: 1.125rem;
    max-width: 600px;
    margin: 0 auto;
}

.details {
    background: var(--card-bg);
    border: 1px solid var(--border-color);
    border-radius: 12px;
    padding: 2rem;
    backdrop-filter: blur(8px);
    box-shadow: 0 10px 30px -10px rgba(0,0,0,0.3);
    transition: transform 0.3s ease, border-color 0.3s ease;
}

/* Micro-animation: Lift card on hover */
.details:hover {
    transform: translateY(-4px);
    border-color: var(--accent-color);
}

.details h3 {
    margin-bottom: 1rem;
    color: var(--accent-color);
    font-size: 1.25rem;
}

.details ul {
    list-style-type: none;
}

.details li {
    margin-bottom: 0.75rem;
    padding-bottom: 0.75rem;
    border-bottom: 1px dashed rgba(255, 255, 255, 0.1);
}

.details li:last-child {
    margin-bottom: 0;
    padding-bottom: 0;
    border-bottom: none;
}

.details strong {
    color: var(--text-primary);
}

/* Footer Styling */
footer {
    text-align: center;
    padding: 2rem;
    border-top: 1px solid var(--border-color);
    font-size: 0.875rem;
    color: var(--text-secondary);
}
```

### Step 2: Link CSS in `index.html`
Now open your `index.html` file. Locate the `<head>` section and add the `<link>` tag pointing to your CSS file:

```html
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My First GitHub Pages Site</title>
    <!-- Link CSS stylesheet below -->
    <link rel="stylesheet" href="style.css">
</head>
```

### Step 3: Commit and Push the Changes
To update your live website with the new styling, commit and push these additions:
```bash
git add index.html style.css
git commit -m "style: link premium CSS with glassmorphism and hover effects"
git push origin main
```
*Go back to your Actions tab on GitHub. Once the new action run finishes, refresh your browser tab running the live site. Your visual customizations are now live!*

---

## Phase 6: Interview Q&A Preparation

Answering questions in an interview isn't just about showing that you memorized instructions—it's about demonstrating you understand the underlying architectural and operational principles. Here is what to say and *why* it matters.

### Q1: What is GitHub Pages?
* **Answer:** GitHub Pages is a static site hosting service offered directly by GitHub that takes HTML, CSS, and JavaScript files straight from a repository, runs them through a build process, and publishes a website.
* **Why it matters:** In production, you don't always need complex backend servers (like Node.js or Python) for simple web layouts, documentation, or landing pages. Knowing when to use a simple static hosting solution saves money, decreases load times, and simplifies infrastructure management.

### Q2: Can you host dynamic apps here?
* **Answer:** No, you cannot host server-side dynamic applications (like PHP, Node.js, Python, or Ruby backends) that require databases or active server computation. However, you *can* host client-side dynamic applications (like Single Page Applications built with React, Vue, or Angular) as long as data fetching is handled entirely on the client side via APIs.
* **Why it matters:** As a DevOps engineer, you must evaluate the hosting requirements of an application. If an app relies on server-side rendering (SSR) or direct database access, GitHub Pages is not an option, and you will need to recommend platform-as-a-service (PaaS) or container orchestration hosting instead.

### Q3: What are the limits of GitHub Pages?
* **Answer:** GitHub Pages repositories have a recommended size limit of **1 GB**. The published site cannot exceed **1 GB** in size. There is a soft bandwidth limit of **100 GB per month**, and sites are subject to a limit of **10 builds per hour**. Additionally, it cannot be used for commercial transactions or high-traffic enterprise operations.
* **Why it matters:** Understanding platform limits prevents service interruptions. If your team plans to host heavy video assets or expects millions of monthly visitors, a CDN-backed storage solution (like AWS S3 + CloudFront) must be selected instead of GitHub Pages to avoid hitting limits or violating Terms of Service.

### Q4: How do you update the website?
* **Answer:** You update the website by making edits to your local files, committing those changes to Git (`git commit`), and pushing those changes to the monitored branch on your GitHub repository (`git push origin main`). GitHub Actions automatically detects the push, runs the deployment pipeline, and updates the live assets.
* **Why it matters:** This is the core concept of **Continuous Integration and Continuous Deployment (CI/CD)**. Instead of manually uploading files via FTP (an outdated and insecure practice), you establish an automated pipeline where code updates automatically translate to production updates.

### Q5: What happens when you delete the repo?
* **Answer:** When you delete a GitHub repository, the corresponding GitHub Pages website is taken down immediately, and its URL will return a `404 Not Found` error.
* **Why it matters:** It demonstrates understanding of dependency lifecycle management. The hosted assets are bound to the repository's lifetime. If you delete the source code repo, you delete the production site, making repository protection and backups highly critical.

### Q6: What is the default file that loads?
* **Answer:** The default file is `index.html`. If that is missing, it looks for `index.md` (which GitHub Pages parses using Jekyll). If neither exists, the server returns a 404 error or a directory listing depending on configurations.
* **Why it matters:** File naming conventions govern web routing. A mismatch in file names (e.g., naming your home page `home.html` or `Index.html` with a capital 'I' on a Linux hosting server) will break the site load, showing you the practical importance of case sensitivity and default routing structures.

### Q7: Can you use a custom domain?
* **Answer:** Yes. In your repository's Pages settings, you can enter a custom domain (e.g., `www.myportfolio.com`). You will need to configure DNS records (like CNAME or A records) with your domain registrar to point to GitHub's server IPs.
* **Why it matters:** DNS (Domain Name System) configuration is a foundational skill in networking and system administration. Using a custom domain masks the hosting provider's URL structure, offering a professional, branded interface to the public.

---

## Phase 7: Project README.md Template

Every high-quality project has professional documentation. Use this markdown template for the `README.md` file in the root of your repository to showcase your work to other engineers.

*Copy the text below, create a file named `README.md` in your project folder, paste it, customize the placeholder brackets `[...]`, and push it to GitHub.*

```markdown
# Static Website Deployment with GitHub Pages

A clean, responsive static homepage designed to showcase HTML/CSS layout capabilities and demonstrate an automated deployment workflow using version control.

## 🚀 Live Link
You can view the live site here: **[Link to your live site, e.g., https://YOUR-USERNAME.github.io/my-static-website/]**

---

## 📋 Task Overview
The goal of this project was to construct a static website from scratch, place it under version control using Git, host it via GitHub Pages, and document the process. 

### Completed Checklist
- [x] Initialized local Git repository
- [x] Drafted a semantic HTML5 structure in `index.html`
- [x] Styled layout using modular CSS with modern HSL/glassmorphic variables
- [x] Configured GitHub Pages deployment in repository settings
- [x] Verified build workflow and URL hosting via GitHub Actions
- [x] Addressed key architectural interview questions regarding static vs. dynamic hosting

---

## 🎨 Visual Preview

*Add a screenshot of your beautiful page here!*
![Live Website Screenshot]([Add path or link to your screenshot here, e.g., assets/screenshot.png])

---

## 🧠 Key Learnings
During this exercise, I solidified my understanding of the following concepts:
1. **Root Routing Conventions:** Why hosting platforms mandate the entry file to be named `index.html`.
2. **Git Workflow & Remote Synchronization:** Managing local commits and matching them with a remote origin repository.
3. **CI/CD Automation:** Seeing first-hand how pushing to the `main` branch triggers an automated build runner (`pages-build-deployment`) to update live web servers.
4. **Architectural Scoping:** Clarifying when to deploy client-side web assets (HTML/CSS/JS) to a serverless CDN platform versus spinning up database-backed compute resources.
```

---

## Mentor Troubleshooting & Debugging Tips

If something isn't working, try these steps first before asking for help:

*   **Problem: Your URL returns a 404 error.**
    *   *Check:* Did you name the file exactly `index.html` (all lowercase)? If it is named `Index.html` or `homepage.html`, the deployment server won't know what to load.
    *   *Check:* Did you choose the right branch (`main`) and folder (`/root`) in the Pages Settings?
    *   *Check:* Did you wait for the GitHub Action to finish? Check the **Actions** tab to ensure the deployment run is green.
*   **Problem: The styling (CSS) changes aren't showing up.**
    *   *Check:* Did you link it correctly in the head? Look at the filename: `href="style.css"`. It must match the case of your file name exactly.
    *   *Check:* Browser caching. Browsers try to save loading time by caching CSS files. Press `Ctrl + F5` (Windows) or `Cmd + Shift + R` (Mac) to force a hard refresh and reload cache.
*   **Problem: Remote changes aren't showing after git push.**
    *   *Check:* Make sure your files were actually saved in your code editor before you committed them! Run `git status` to see if there are any uncommitted changes locally.
