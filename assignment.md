# Day 5 Assignment

## A) User Manual Procedure
Prerequisites: GitHub account, Git, local folder, Git Bash, internet.
1. Sign in to GitHub. (Dashboard opens)
2. Click + -> New repository. (Form opens)
3. Name repo my-first-repo. (Available)
4. Click Create repository. (Quick setup opens)
5. Copy HTTPS URL. (URL copied)
6. Open Git Bash. (Prompt ready)
7. cd <folder>. (Folder changed)
8. git init. (Repo initialized)
9. git branch -M main. (Branch main)
10. git add . (Files staged)
11. git commit -m "Initial commit". (Committed)
12. git remote add origin <URL>. (Linked)
13. git push -u origin main. (Pushed)
14. Refresh GitHub. (Files online)
Screenshot: Quick setup showing HTTPS, URL box, copy icon, address bar.
Troubleshooting: fatal: not a git repository -> cd into folder and run git init.

## B) API Reference — Create Task
POST /api/v1/projects/{projectId}/tasks
Desc: Creates a task for an authenticated user.
Headers: Authorization: Bearer <token>, Content-Type: application/json
Params: projectId (UUID, req), title (string, req), description (string, opt), assigneeId (UUID, req), dueDate (YYYY-MM-DD, req), priority (low|medium|high, req)
Codes: 201 created, 400 bad request, 401 unauthorized, 403 forbidden, 404 not found, 409 conflict, 422 validation, 429 rate limit, 500 server error
Req: {"title":"Set up CI/CD pipeline","assigneeId":"usr_8f92a1c4-5b3e-4d10-9a77-22e41b09c311","dueDate":"2027-01-15","priority":"high"}
Res 201: {"id":"tsk_3d71e904-12a8-4c6f-88b2-91f04a6d2201","status":"todo"}

## C) Executive Summary
Over four weeks, we evaluated MySQL, PostgreSQL, and MongoDB for the university student records system (200 staff, ACID integrity, small IT team). We recommend PostgreSQL for reliability and simple maintenance; data integrity and ease of maintenance drove the choice.
