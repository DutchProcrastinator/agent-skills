---
name: import-tampermonkey-script
description: "Add GPL-3.0 license, missing @namespace/@description, create a GitHub repository, push, and add @updateURL/@downloadURL for auto-updates"
---

Import an existing Tampermonkey userscript into a new GitHub repository with GPL-3.0 licensing and auto-update URLs:

1. **Locate the userscript:**
   - Identify the `.user.js` file from the user's prompt or the current working directory. If none is found or multiple exist without a clear target, ask the user which file to import.
   - Ensure the script filename ends with `.user.js` (rename it from `.js` to `.user.js` if needed so Tampermonkey recognizes it).

2. **Add GPL-3.0 license:**
   - Check the script's folder for a `LICENSE` file. If missing, create a standard GNU General Public License v3.0 (`LICENSE`) file in the folder.
   - In the script's `==UserScript==` metadata block, ensure `// @license      GPL-3.0-or-later` is present (add it if missing).

3. **Ensure `@namespace` and `@description`:**
   - Inspect the `==UserScript==` block.
   - If `// @namespace` is missing, add one (e.g., `https://github.com/<owner>/<repo>` or the user's GitHub profile URL).
   - If `// @description` is missing or empty, write a concise 1-line description based on what the script does.

4. **Create GitHub repository and push:**
   - Initialize Git in the folder (`git init`) if not already a repository, and make an initial commit with the script and `LICENSE`.
   - Create a new GitHub repository using `gh repo create` (defaulting to the folder/script slug; ask visibility if unclear) and push to `origin` (`main`).

5. **Add auto-update URLs:**
   - Determine the raw GitHub URL for the script: `https://raw.githubusercontent.com/<owner>/<repo>/main/<filename>.user.js`.
   - Add or update `// @updateURL` and `// @downloadURL` in the `==UserScript==` block with that raw URL.
   - Commit the metadata update and push to `origin`.
