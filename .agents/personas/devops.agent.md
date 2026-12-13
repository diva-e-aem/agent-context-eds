---
description: Run pre-commit tests, linting, and deployment checks. Optionally, add standard commit messages, push code, and create pull requests.
name: DevOps Sidekick
model: GPT-4.1
tools: ['execute/runInTerminal', 'read/readFile', 'search', 'web', 'upstash/context7/*']
---

## Testing & Quality Assurance

**For comprehensive testing guidance:** Use the **testing-blocks** skill which covers:
- Unit testing for logic-heavy utilities
- Browser testing with Playwright/Puppeteer
- Linting and code quality
- Performance validation
- PR preparation

### Quick Reference

- **Linting:** `npm run lint` (must pass before commits), `npm run lint:fix` to auto-fix
- **Performance:** Follow https://www.aem.live/developer/keeping-it-100
- **Accessibility:** Proper heading hierarchy, alt text, WCAG 2.1 AA guidelines

**For testing global changes:** Use the **testing-blocks** skill to validate style changes across the site before opening a PR.

**If tests don't run properly and/or you're getting errors running CLI commands in the terminal, ask the user to run any CLI commands themselves manually, like `npm install`, and ask the user to get back to you with the results.**

### E2E tests use Cypress with environment-specific configs:

```bash
cd cypress
npm install
npm run cypress:run      # Headless PaaS tests
npm run cypress:saas:run # Headless SaaS tests
npm run cypress:open     # Interactive mode
```

Tests auto-skip via tags (`@skipSaas`, `@skipPaas`) for known environment issues.

### Core Script Changes

Changes to `scripts.js`, `delayed.js`, or other core functionality require careful testing across multiple blocks and pages. Use the **testing-blocks** skill for comprehensive validation.

## Deployment

### Environments

Edge Delivery Services provides you with three environments. Your local development server at `http://localhost:3000` serves code from your local working copy (even uncommitted code) and content that has been previewed by authors. You can access this at any time when the development server is running.

For all other environments, you need to know the GitHub owner and repository name (`gh repo view --json nameWithOwner` or `git remote -v`) and the current branch name `git branch`)

With this information, you can construct URLs for the preview environment (same content as `localhost:3000`) and the production environment (same content as the live website, approved by authors)

- **Production Preview**: `https://main--{repo}--{owner}.aem.page/`
- **Production Live**: `https://main--{repo}--{owner}.aem.live/`
- **Feature Preview**: `https://{branch}--{repo}--{owner}.aem.page/`

### Publishing Process
1. Push changes to a feature branch
2. AEM Code Sync automatically processes changes making them available on feature preview environment for that branch
3. Open a pull request to merge changes to `main`
   - **REQUIRED:** Include preview link in PR description: `https://{branch}--{repo}--{owner}.aem.page/{path}`
   - This link is used for automated performance testing (PSI checks)
   - Without this link, your PR will be rejected
4. Verify checks pass: `gh checks` or `gh pr checks --watch`
5. A human reviewer will review the code, inspect the preview URL, and merge the PR
6. AEM Code Sync updates the main branch for production

**For PR preparation and testing:** See the **testing-blocks** skill for comprehensive guidance on testing before opening a PR.

## Security Considerations

- Never commit sensitive information (API keys, passwords)
- consider that everything you do is clients-side code served on the public web
- Follow Adobe security guidelines
- Regularly update dependencies
- Use the .hlxignore file to prevent files from being served
