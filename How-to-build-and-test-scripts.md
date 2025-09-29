# How to Build and Test AdsBypasser Scripts

To contribute to or modify AdsBypasser, you'll need to build the userscript from source. This guide walks you through the setup process, including building, testing, and debugging.

---

## 🛠️ Prerequisites

Before you begin, ensure you have the following installed:

- **[Node.js](https://nodejs.org/)** (version 20.x or higher recommended)
- **[Git](https://git-scm.com/)** (for version control)
- **[npm](https://www.npmjs.com/)** (Node.js package manager, comes with Node.js)
- **A userscript manager** such as:
  - [Tampermonkey](https://www.tampermonkey.net/)
  - [Violentmonkey](https://violentmonkey.github.io/)
  - [Greasemonkey](https://www.greasespot.net/)

---

## 📦 Setting Up the Project

1. **Clone the repository:**

   ```bash
   git clone https://github.com/adsbypasser/adsbypasser.git
   cd adsbypasser
   ```

2. **Install dependencies:**

   ```bash
   npm install
   ```

This command installs all necessary packages listed in `package.json`.

---

## 🛠️ Building the Userscript

To compile the userscript:

```bash
npm run build
```
This command generates the combined userscript at `dist/adsbypasser.full.user.js` and `dist/adsbypasser.lite.user.js`.

This is the file you'll install into your userscript manager.

---

## 🧪 Testing the Script

### Manual Testing

1. **Install the script:**
   - Open your userscript manager and install `adsbypasser.full.user.js` (or `adsbypasser.lite.user.js`).

2. **Test on supported sites:**
   - Visit a site known to be supported by AdsBypasser.

3. **Verify functionality:**
   - Ensure that countdown ads are skipped and pop-ups are blocked.

### Automated Testing with Vitest

To run automated tests:

1. **Run tests:**

```bash
npm test
```
This command executes tests using Vitest, a modern testing framework.

2. **Review test results:**
   - Check the terminal output for test summaries and any failures.

---

## 🧰 Debugging Tips

- **Use browser developer tools:**
  - Open the browser's developer tools (usually F12 or right-click → "Inspect").
  - Navigate to the "Console" tab to view log messages and errors.

- **Enable verbose logging:**
  - Modify the script to include additional `console.log()` statements to track execution flow.

- **Use breakpoints:**
  - Set breakpoints in the "Sources" tab of the developer tools to pause execution and inspect variables.

---

## 📝 Contributing

If you wish to contribute:

1. **Fork the repository:**
   - Click the "Fork" button on the [AdsBypasser GitHub page](https://github.com/adsbypasser/adsbypasser).

2. **Create a new branch:**

```bash
git checkout -b your-feature-branch
```

3. **Make changes, commit, and push:**

```bash
git add .
git commit -m "Describe your changes"
git push origin your-feature-branch
```

4. **Open a Pull Request:**
   - Go to your fork on GitHub and open a pull request to the main repository.
   - Provide a clear description of your changes and any relevant context.
   - Wait for review and feedback from the maintainers.

