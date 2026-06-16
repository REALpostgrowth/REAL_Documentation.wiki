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

<img width="752" height="662" alt="image" src="https://github.com/user-attachments/assets/1e54b28c-0568-4a9c-9cfc-6be11378e755" />

This brings the latest changes from `main` into your current development branch.

Use this before opening a pull request, or before asking for integration review.

If GitHub Desktop shows conflicts, stop and ask the Integ