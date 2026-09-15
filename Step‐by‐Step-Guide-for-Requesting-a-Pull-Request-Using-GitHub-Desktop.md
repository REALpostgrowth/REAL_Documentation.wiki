This section is for module owners who use the GitHub Desktop application instead of the command line.

A pull request can only include changes that have been committed and pushed to GitHub. If changes are only saved locally on a computer, GitHub cannot see them.

## Step 1: Open the Repository in GitHub Desktop

Open GitHub Desktop and make sure the correct repository is selected.

Check the repository name in the top-left corner of GitHub Desktop.
<img width="940" height="492" alt="image" src="https://github.com/user-attachments/assets/6fc04900-7cdc-4a6d-b889-ad75ab974b3b" />


If the repository is not open:

1. Click **Add**.
2. Click **Add local repository** or **Clone repository**.
3. Select the correct repository.
4. Click **Add repository** or **Clone**.

<img width="832" height="393" alt="image" src="https://github.com/user-attachments/assets/ca0720c3-2b80-4bcd-bb6b-fb0d01222251" />

## Step 2: Make Sure You Are on Your Development Branch

At the top of GitHub Desktop, click **Current Branch**.

Select your development branch.

<img width="931" height="1022" alt="image" src="https://github.com/user-attachments/assets/8da75350-b763-45cd-8006-9713f41ff19b" />

> [!IMPORTANT]  
> Do not work directly on:`main`. If you are currently on main, create or switch to a development branch before making changes.

## Step 4: Update Your Branch Before Continuing
Before requesting integration, make sure your local work is up to date. Click: Fetch Origin
<img width="932" height="385" alt="image" src="https://github.com/user-attachments/assets/f2db68a4-028d-43a3-9dd5-3b1d8a408934" />

In GitHub Desktop:

1. Make sure you are on your development branch, not `main`.
2. Click **Branch** in the top menu.
3. Click **Update from main**.

> [!IMPORTANT]  
> If using GitHub desktop, ensure all your local changes are committed before updating from main, as this can silently delete uncommitted changes.

<img width="752" height="662" alt="image" src="https://github.com/user-attachments/assets/1e54b28c-0568-4a9c-9cfc-6be11378e755" />

This brings the latest changes from `main` into your current development branch.

Use this before opening a pull request, or before asking for integration review.

If GitHub Desktop shows conflicts, stop and ask the Integration and Release Coordinator (Juliana) for help. 

### Step 5: Make and Save Your Changes

Edit the model files using your preferred editor, for example:Visual Studio Code, Spyder, Jupyter Notebook or Neovim. Save your files after editing.
GitHub Desktop will automatically detect saved file changes.

### Step 6: Review the Changed Files

In GitHub Desktop, open the Changes tab. Review the list of changed files carefully. Make sure the pull request includes only files that belong to your change.

<img width="1163" height="981" alt="image" src="https://github.com/user-attachments/assets/8479f591-71b1-4596-8068-c93a5b7db1f6" />

> [!IMPORTANT]
> Avoid committing unnecessary files such as: __pycache__/
.ipynb_checkpoints/
.DS_Store
temporary files
unrelated output files. If a file should not be included, uncheck it in the file list.

### Step 7: Write a Commit Message
At the bottom-left of GitHub Desktop, write a short commit message in the Summary field.

<img width="1028" height="1004" alt="image" src="https://github.com/user-attachments/assets/3216b24d-9963-475f-b971-368091238987" />

> [!NOTE]
> Good examples:
>* Update transport module demand calculation
>* Fix labour module output formatting
>* Add buildings energy demand scenario
>* Update industry production capacity inputs

Use the optional Description field if you need to explain more details.

### Step 8: Commit Your Changes
Click: Commit to [your branch]. This saves the selected changes into Git history on your local branch.
<img width="1028" height="1004" alt="image" src="https://github.com/user-attachments/assets/280e1723-f994-4624-9ebe-dc80712d511c" />

> [!IMPORTANT]
> Saving a file is not the same as committing it. The change must be committed before it can be included in a pull request.

### Step 9: Push or Publish Your Branch to GitHub
After committing, click: Push origin. This sends your committed changes to GitHub.
<img width="885" height="346" alt="image" src="https://github.com/user-attachments/assets/c8068f31-7a63-4170-b144-02a7d1da244a" />

> [!IMPORTANT]
> Committing saves the change locally. Pushing or publishing sends the change to GitHub

### Step 10: Create the Pull Request

You can preview the Pull Request (PR) by clicking on `Preview Pull Request`,  GitHub Desktop will show a preview of the differences between your branch and the base branch. Make sure the base branch is `main`.  When ready, click on `Create Pull Request`.  
<img width="788" height="651" alt="image" src="https://github.com/user-attachments/assets/e2cfd34e-81bb-4e9e-8985-8158fa46fc19" />

GitHub Desktop will open GitHub in your browser.
On GitHub, complete the pull request title and description.
**The pull request description should include:**
* Summary of changes.
* Reason for the change.
* Affected module or modules.
* Affected inputs, outputs, or scenarios.
* Tests or manual checks performed.
* Related issues, if any.
* Known limitations or remaining concerns.

### Step 11: Add the Correct Label
* If the pull request is ready for weekly integration, add: `ready-for-integration`
* If it still needs work, add: `needs-fixes`
* If it is blocked by a conflict, missing decision, or dependency, add: `blocked`
* If it needs review from another team member, add: `needs-review`

### Step 12: Request Review
Request review from the relevant person, module owner, or integration coordinator.
Once the pull request is reviewed, approved, and integration checks pass, it can be merged into main.

### Step 11: Respond to Review or Integration Feedback
If the coordinator, the module owner should respond before the Friday integration window when possible.
Common requested fixes may include:
* Updating the branch with the latest `main`.
* Resolving merge conflicts.
* Adding missing documentation.
* Explaining output changes.
* Fixing execution errors.
* Clarifying affected modules.

### Step 13: Support Conflict Resolution
If the pull request conflicts with another module or with `main`, the module owner is responsible for helping resolve the conflict.
Minor conflicts may be handled by the coordinator.
Major conflicts should be resolved by the relevant module owners.
