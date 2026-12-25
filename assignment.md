# Exercises

## A) User Manual Procedure — GitHub Repo & First Commit
- Prerequisites: GitHub account, Git, project folder, terminal, internet.
- Steps:
  1. Sign in to GitHub. (Expected: dashboard opens)
  2. Click + -> New repository. (Expected: form opens)
  3. Name repo e.g. my-first-repo. (Expected: available)
  4. Click Create repository. (Expected: quick setup page opens)
  5. Copy HTTPS URL. (Expected: URL copied)
  6. Open Git Bash. (Expected: prompt ready)
  7. cd <folder>. (Expected: folder changed)
  8. git init. (Expected: repo initialized)
  9. git branch -M main. (Expected: branch main)
  10. git add .. (Expected: staged)
  11. git commit -m "Initial commit". (Expected: committed)
  12. git remote add origin <URL>. (Expected: linked)
  13. git push -u origin main. (Expected: pushed)
  14. Refresh GitHub. (Expected: files visible)
- Screenshot: GitHub Quick setup page showing HTTPS URL.
- Troubleshooting: fatal: not a git repository -> run git init inside project folder.

## B) API Reference Entry — Create Task
- Endpoint: POST /api/v1/projects/{projectId}/tasks
- Headers: Authorization: Bearer <token>, Content-Type: application/json
- Path param: projectId (string, UUID, required)
- Body: title (string, req), description (string, opt), assigneeId (string, UUID, req), dueDate (YYYY-MM-DD, req), priority (low|medium|high, req)
- Status codes: 201, 400, 401, 403, 404, 409, 422, 429, 500
