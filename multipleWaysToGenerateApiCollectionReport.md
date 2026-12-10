# Newman: Running Postman Collections and Generating HTML Reports

This guide documents how to run Postman collections locally with Newman,
generate HTML reports, and prepare the project for Jenkins execution
using local files or a GitHub repository.

## 1. My Environment

  -------------------------------------------------------------------------------------------------------
  Configuration                       My details
  ----------------------------------- -------------------------------------------------------------------
  Operating system                    Windows

  Terminal                            Git Bash (MINGW64)

  Working directory                   `/d/PostmanTesting`

  Newman version                      `6.2.3`

  Collection file                     `09Swagger.postman_collection.json`

  HTML reporter                       `newman-reporter-htmlextra`

  GitHub repository                   [QA-Automation](https://github.com/vivekanandadash/QA-Automation)
  -------------------------------------------------------------------------------------------------------

## 2. Approach 1: Run a Collection Locally Using Newman

**Objective:** Run a Postman collection stored on my local machine and
generate an HTML execution report.

### Step 1: Open Git Bash and navigate to the project directory

``` bash
cd /d/PostmanTesting
```

### Step 2: Add the npm global directory to PATH

In my current Git Bash setup, I used:

``` bash
export PATH="$PATH:/c/Users/91865/AppData/Roaming/npm"
```

This makes globally installed npm commands available in the current Git
Bash session. If I open a new terminal and Newman is not recognized, I
may need to run this command again or add the directory to my permanent
PATH.

### Step 3: Verify the Newman installation

``` bash
newman -v
```

My installed version:

``` text
6.2.3
```

### Step 4: Install the HTML Extra reporter

``` bash
npm install -g newman-reporter-htmlextra
```

The HTML Extra reporter creates a more detailed HTML report than the
basic CLI output.

### Step 5: Run the collection in the terminal

``` bash
newman run 09Swagger.postman_collection.json
```

This executes the collection and displays the results in the terminal.

### Step 6: Run the collection and generate an HTML Extra report

``` bash
newman run 09Swagger.postman_collection.json -r htmlextra
```

**Important:** Because I installed `newman-reporter-htmlextra`, the
reporter name in the Newman command is `htmlextra`.

By default, the reporter generally creates a `newman` output folder in
the current working directory and writes the HTML report there. Check
the terminal output and the generated files to confirm the exact report
location and filename.

## 3. Approach 2: Run a Collection Remotely Using a Postman Collection URL

**Objective:** Run a collection using its shared Postman URL instead of
selecting a local collection JSON file.

Replace the placeholder below with a valid collection sharing URL.

### Run the remote collection

``` bash
newman run "YOUR_POSTMAN_COLLECTION_URL"
```

### Run the remote collection and generate an HTML Extra report

``` bash
newman run "YOUR_POSTMAN_COLLECTION_URL" -r htmlextra
```

The collection URL must be accessible to Newman. If the collection is
private or requires authentication, use an appropriate supported access
method rather than assuming the shared URL is publicly accessible.

## 4. Approach 3: Run a Collection in Jenkins Using Local Files

**Objective:** Configure Jenkins to execute a Postman collection that is
available on the machine or workspace used by the Jenkins job.

### Basic workflow

``` text
Local Postman collection
        |
        v
Jenkins job / workspace
        |
        v
Newman execution
        |
        v
HTML Extra report
```

### Newman build command

If the collection JSON file is present in the Jenkins job's working
directory, the build step can run:

``` bash
newman run 09Swagger.postman_collection.json -r htmlextra
```

**Prerequisites:**

-   The collection JSON file must be available in the Jenkins workspace.
-   Node.js and Newman must be installed and accessible to the Jenkins
    agent.
-   The `newman-reporter-htmlextra` package must be installed in the
    environment used by Jenkins.
-   Configure Jenkins to archive or publish the generated HTML report if
    it needs to be viewed from the Jenkins job.

> Note: This section records the execution approach. The exact Jenkins
> job configuration depends on whether Jenkins runs on Windows or Linux
> and whether it uses a Freestyle project or Pipeline.

## 5. Approach 4: Run a Collection in Jenkins by Fetching the Project from GitHub

**Objective:** Store the Postman automation project in GitHub and
configure Jenkins to fetch the repository before running Newman.

My GitHub repository:

<https://github.com/vivekanandadash/QA-Automation>

### Part A: Push the local project to GitHub

Run these commands from the local project directory.

#### Step 1: Navigate to the project directory

``` bash
cd /d/PostmanTesting
```

#### Step 2: Initialize the local Git repository

``` bash
git init
```

This initializes Git tracking in the project directory.

#### Step 3: Connect the local repository to GitHub

``` bash
git remote add origin https://github.com/vivekanandadash/QA-Automation.git
```

This adds the GitHub repository as the remote named `origin`.

If `origin` is already configured, check it with:

``` bash
git remote -v
```

If the URL needs to be corrected, use:

``` bash
git remote set-url origin https://github.com/vivekanandadash/QA-Automation.git
```

#### Step 4: Add project files to the staging area

``` bash
git add .
```

This stages all files that are not excluded by `.gitignore`.

Before committing, check what will be committed:

``` bash
git status
```

Do not commit passwords, access tokens, private environment files, or
other secrets.

#### Step 5: Commit the changes

``` bash
git commit -m "Add Postman API automation collection"
```

This saves the staged changes in the local Git repository.

#### Step 6: Check the current branch

``` bash
git branch
```

If the branch is `main`, push with:

``` bash
git push -u origin main
```

If the branch is `master`, push with:

``` bash
git push -u origin master
```

The `-u` option sets the upstream branch, making later pushes easier.

### Part B: Configure Jenkins to fetch the GitHub repository

After the project has been pushed to GitHub:

1.  Open Jenkins.

2.  Create a new Freestyle Project (or create a Pipeline job if using a
    Jenkinsfile).

3.  Open **Source Code Management** and select **Git**.

4.  Enter the repository URL:

    ``` text
    https://github.com/vivekanandadash/QA-Automation.git
    ```

5.  Configure the correct branch, such as `*/main` or `*/master`.

6.  If the repository is private, configure Jenkins credentials with the
    required access.

7.  Add a build step that runs Newman.

8.  Execute the Jenkins job and review the console output.

9.  Configure Jenkins to archive or publish the generated HTML report.

Example Newman command, assuming the collection is in the workspace
root:

``` bash
newman run 09Swagger.postman_collection.json -r htmlextra
```

**Important:** The collection path in the command must match its actual
location inside the checked-out repository. If it is inside a subfolder,
include that relative path.

## 6. My Newman Execution Results

The terminal output I recorded for `09Swagger` showed the following
results:

  Metric                                Result
  ------------------------------ -------------
  Iterations executed                        1
  Requests executed                         13
  Requests failed                            0
  Test scripts executed                      8
  Pre-request scripts executed               2
  Assertions executed                       13
  Total run duration               8.9 seconds
  Total data received                914.55 KB
  Average response time                 604 ms
  Minimum response time                 253 ms
  Maximum response time               1,954 ms

**Result:** All 13 recorded assertions passed, and Newman reported zero
failed requests in that run.

## 7. Quick Revision: Newman and Git Commands

  --------------------------------------------------------------------------------
  Command                                      Purpose
  -------------------------------------------- -----------------------------------
  `newman -v`                                  Check the installed Newman version

  `newman run collection.json`                 Execute a local collection

  `newman run collection.json -r htmlextra`    Execute a collection and generate
                                               an HTML Extra report

  `npm install -g newman-reporter-htmlextra`   Install the HTML Extra reporter
                                               globally

  `git init`                                   Initialize a local Git repository

  `git remote add origin URL`                  Add a remote GitHub repository

  `git remote -v`                              Display configured remote
                                               repositories

  `git add .`                                  Stage all non-ignored project files

  `git status`                                 Check staged and unstaged changes

  `git commit -m "message"`                    Commit staged changes

  `git branch`                                 Check the current branch

  `git push -u origin main`                    Push the `main` branch and set its
                                               upstream
  --------------------------------------------------------------------------------

## 8. Recommended Learning Order

1.  Run a local Postman collection using Newman.
2.  Generate an HTML Extra report locally.
3.  Run a collection using a shared Postman URL.
4.  Understand how Jenkins executes a local collection.
5.  Push the automation project to GitHub.
6.  Configure Jenkins to fetch the GitHub repository and execute Newman.
7.  Configure Jenkins to publish or archive the HTML report.

------------------------------------------------------------------------

**My project:** [QA-Automation on
GitHub](https://github.com/vivekanandadash/QA-Automation)
