# Day 5 Assignment — Technical Writing

## A) User Manual Procedure — Setting Up a GitHub Repository and Making a First Commit
Prerequisites: GitHub account, Git, local project folder with at least one file, Git Bash, internet.
1. Sign in to GitHub. (Dashboard opens)
2. Click + -> New repository. (Creation form opens)
3. Enter repo name e.g. my-first-repo. (Name shows available)
4. Click Create repository without init options. (Quick setup page opens)
5. Copy HTTPS URL. (URL copied)
6. Open Git Bash. (Prompt appears)
7. Run cd <folder>. (Switches to folder)
8. Run git init. (Initializes repo)
9. Run git branch -M main. (Branch becomes main)
10. Run git add . (Files staged)
11. Run git commit -m "Initial commit". (Snapshot saved)
12. Run git remote add origin <HTTPS-URL>. (Remote linked)
13. Run git push -u origin main. (Pushed to GitHub)
14. Refresh GitHub page. (Files appear online)

Screenshot: GitHub Quick setup page showing HTTPS selected, URL box, copy icon, and address bar.
Troubleshooting: fatal: not a git repository -> cd into the project folder and run git init.
## B) API Reference Entry — Create Task
Endpoint: POST /api/v1/projects/{projectId}/tasks
Description: Creates a new task inside a project for an authenticated user and returns the created record.
Headers: Authorization: Bearer <token> (required), Content-Type: application/json (required).
Path param: projectId (string, UUID, required).
Body params: title (string, req), description (string, opt), assigneeId (string, UUID, req), dueDate (YYYY-MM-DD, req), priority (low|medium|high, req).
Status codes: 201 created, 400 bad request, 401 unauthorized, 403 forbidden, 404 not found, 409 conflict, 422 validation error, 429 rate limit, 500 server error.
Request JSON: {"title":"Set up CI/CD pipeline","description":"Configure automated unit tests and lint checks.","assigneeId":"usr_8f92a1c4-5b3e-4d10-9a77-22e41b09c311","dueDate":"2027-01-15","priority":"high"}
Response 201 JSON: {"id":"tsk_3d71e904-12a8-4c6f-88b2-91f04a6d2201","projectId":"prj_55c10b82-7e44-419a-a312-0c8e77d19044","title":"Set up CI/CD pipeline","description":"Configure automated unit tests and lint checks.","assigneeId":"usr_8f92a1c4-5b3e-4d10-9a77-22e41b09c311","dueDate":"2027-01-15","priority":"high","status":"todo","createdAt":"2026-12-25T14:29:00Z"}
## C) Technical Report Executive Summary
Over four weeks, we evaluated MySQL, PostgreSQL, and MongoDB for the university's student records system (structured data, up to 200 concurrent staff, ACID integrity, small IT team). We recommend PostgreSQL for its balance of reliability and simple maintenance. Data integrity and ease of maintenance drove the choice; MongoDB risks inconsistent records and MySQL has weaker relational safeguards.
