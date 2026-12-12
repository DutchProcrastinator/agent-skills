---
name: new-tampermonkey-script
description: "Scaffold a new Tampermonkey userscript boilerplate with GPL-3.0 license and standard metadata"
---

Create a new Tampermonkey userscript from a clean boilerplate:

1. **Gather script details:**
   - Extract the script name (and `kebab-case` filename `<slug>.user.js` — always use the `.user.js` extension), target `@match` URL pattern(s), and short description from the prompt.
   - If the script name or `@match` pattern is missing, ask the user before creating files.
   - Resolve the target directory (current directory if empty/appropriate, or `~/Projects/<slug>`).

2. **Create `<slug>.user.js`:**
   - Write the userscript with the following boilerplate:
     ```javascript
     // ==UserScript==
     // @name         <Script Name>
     // @namespace    https://github.com/<owner>/<slug>
     // @version      0.1.0
     // @description  <Short description>
     // @author       <Author>
     // @match        <Target URL pattern>
     // @grant        none
     // @license      GPL-3.0-or-later
     // ==/UserScript==

     (function () {
         'use strict';

         // Your code here...
     })();
     ```

3. **Optional project files:**
   - If scaffolding a new dedicated folder, also add a GPL-3.0 `LICENSE` file and a minimal `README.md` with installation instructions.
   - Remind the user they can run `/import-tampermonkey-script` later to publish it to GitHub with auto-update URLs.
