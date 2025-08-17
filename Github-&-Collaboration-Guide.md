**Workflow:** We are using the **Feature Branch Workflow.** This ensures a clean and stable `main` branch at all times. All new work is done on separate branches and merged only after a thorough code review.

**Standard Process:**
1. **Get latest code:** Run `git pull` on the `main` branch.
2. **Create a new branch:** Use a descriptive name like `feature/list-ui` for new tasks.
3. **Work & Commit:** Make small, logical commits with clear messages.
4. **Push: **Push the new branch to GitHub.
5. **Pull Request (PR):** Open a PR to merge your branch into `main`. _**At least one other group member must review and approve the code before merging.**_

**Commit Message Convention:** We use a simple convention: `[type]: [short description]`.
* `feat`: A new feature (e.g., _feat: implement map page_).
* `fix`: A bug fix (e.g., fix: `incorrect marker coordinates`).
* `chore`: A project maintenance task (e.g., `chore: update dependencies`).

**Issue Tracking:** We manage all tasks on the GitHub Issues page. Before starting a task, a member is assigned to the corresponding issue. This ensures clear ownership and accountability.