# ATU Project Board

CI/CD pipeline assignment (Task 3).

## Step 1 – Website

A basic static website with four pages:

| Page | File |
|---|---|
| Home – ATU Project Board | `index.html` |
| About | `about.html` |
| Project Details | `project.html` |
| Contact (name, email, message) | `contact.html` |

Shared files: `css/style.css` (styling) and `js/main.js` (menu and contact form validation).

## How to view it

Method 1:
Double-click `index.html` to open it in a web browser. No installation is needed.

Method 2:
Requires Node.js 22 or newer. The project has no npm dependencies.

```powershell
cd atu-project-board
npm start
```

Then open http://localhost:3000 in a web browser. Press `Ctrl+C` to stop the server.

## Step 2 – Automated build & test (GitHub Actions)

### Tests

All tests use Node's built-in test runner (`node:test`), so nothing needs to be installed.

| Type | File | What it checks |
|---|---|---|
| Unit | `test/unit/validation.test.js` | Contact form rules: required fields, valid and invalid email addresses, message length (10–1000 characters), name length (80 characters max), non-text input |
| Integration | `test/integration/site.test.js` | Starts the real server and checks: pages load, the project board columns and card counts, contact form fields and labels, correct content types, 404 for missing pages, blocking of path traversal and files outside the site, GET-only requests |

Run them from the `atu-project-board` folder:

| Command | What it does |
|---|---|
| `npm test` | Runs all tests |
| `npm run test:unit` | Runs the unit tests only |
| `npm run test:integration` | Runs the integration tests only |
| `npm run test:coverage` | Runs all tests, prints a coverage report, writes `test-results.xml` (JUnit format) and fails if line coverage is below 80% |

### Pipeline

The workflow is in `.github/workflows/ci.yml`.

**It runs on:**

- every push to any branch
- pull requests to `main` or `develop`
- a manual start from the **Actions** tab

**Steps:**

1. Check out the code
2. Set up Node.js 22
3. Build: syntax check every JavaScript file with `node --check`
4. Run the unit tests
5. Run the integration tests
6. Run the coverage report. The pipeline fails if line coverage is below 80%.
7. Add the test results to the run summary
8. Upload `test-results.xml` as a downloadable artifact

If any step fails, the run is marked as failed on GitHub.


### Results

- 36 tests, all passing
- Line coverage: 93% overall (`validation.js` 94.87%, `server.js` 91.80%)
- Latest GitHub Actions run: [CI run on `feature-webpage`](https://github.com/SasikalaGV/Task3-CICD-Pipeline/actions/runs/44287517679) – **passed**

### Evidence

**Local test runs**

| Evidence | Screenshot |
|---|---|
| Server started with `npm start` | ![Server started](images/start%20server.png) |
| Website during integration testing | ![Project screen at integration test stage](images/project%20screen%20at%20integration%20test%20stage.png) |
| Unit test results | ![Unit test results](images/Unit%20test%20results.png) |
| Coverage report | ![Unit test coverage report](images/unit%20test%20coverage%20report.png) |

**GitHub Actions run**

<!-- TODO: Save the GitHub Actions screenshots in the images folder with these names, then delete this comment.
| Evidence | Screenshot |
|---|---|
| Successful workflow run | ![GitHub Actions run](images/github-actions-run.png) |
| Job steps passing | ![GitHub Actions job steps](images/github-actions-steps.png) |
| Run summary and test-results artifact | ![GitHub Actions summary](images/github-actions-summary.png) |
-->



## Pipeline plan – one tool per stage

| Stage | Tool |
|---|---|
| 1. Source code management | Git & GitHub |
| 2. Automated build & test | GitHub Actions |
| 3. Static analysis & security | Trivy |
| 4. Containerisation | Docker |
| 5. Deployment | Kubernetes (Minikube) |
| 6. Monitoring & logging | Prometheus |

## Source code management
GitHub repository SasikalaGV/ Task3-CICD-Pipeline is used to store the code changes through Visual Studio Code. 

![GitHub-Repo branches](<images/Code base from GitHub.png>)

## Automated Build & Test
GitHub Acions is used to store the abutomated build from every push and pull requests to the main branch

![GitHub Workflow](<images/GitHub workflow.png>)

