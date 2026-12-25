# Day 5 Assignment

## A) User Manual
Prereq: GitHub, Git, folder, Git Bash, internet.
1. Sign in (Dashboard)
2. + -> New repo (Form)
3. Name my-first-repo (Available)
4. Create repo (Quick setup)
5. Copy HTTPS URL (Copied)
6. Open Git Bash (Prompt)
7. cd <folder> (Changed)
8. git init (Initialized)
9. git branch -M main (main)
10. git add . (Staged)
11. git commit -m "Initial commit" (Saved)
12. git remote add origin <URL> (Linked)
13. git push -u origin main (Pushed)
14. Refresh GitHub (Online)
Screenshot: HTTPS selected, URL box, copy icon, address bar.
Fix: fatal: not a git repository -> cd into folder and run git init.

## B) API Reference
POST /api/v1/projects/{projectId}/tasks
Creates a task for an authenticated user.
Headers: Authorization: Bearer <token>, Content-Type: application/json
Params: projectId (UUID, req), title (str, req), description (str, opt), assigneeId (UUID, req), dueDate (YYYY-MM-DD, req), priority (low|medium|high, req)
Codes: 201 created, 400 bad request, 401 auth, 403 forbidden, 404 not found, 409 conflict, 422 validation, 429 rate limit, 500 server
Req: {"title":"Set up CI/CD pipeline","assigneeId":"usr_8f92a1c4-5b3e-4d10-9a77-22e41b09c311","dueDate":"2027-01-15","priority":"high"}
Res: {"id":"tsk_3d71e904-12a8-4c6f-88b2-91f04a6d2201","status":"todo"}

## C) Executive Summary
Evaluated MySQL, PostgreSQL, and MongoDB for 4 weeks for the university student records system (200 staff, ACID integrity, small IT team). Recommend PostgreSQL for reliability and easy maintenance; data integrity and ease of maintenance drove the choice.
