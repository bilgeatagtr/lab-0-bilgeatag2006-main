## LAB 0 PROCEDURES

This document explains how to work on Lab 0 and submit your work. Lab 0 consists of four small exercises in `lab0-task1` through `lab0-task4`. The legacy `Project_3` folder is not used for this lab.

### Prerequisites
- .NET 8 SDK installed
- Git installed (if using the Git workflow)
- A code editor (VS Code recommended)

## Workflows

### Option A: Clone with Git and work locally
1. Clone your repository and open it in your editor.
```bash
git clone <your-repo-url>
cd <your-repo-folder>
```
2. Run each task from the repo root or inside the task folder.
```bash
dotnet run --project lab0-task1
dotnet run --project lab0-task2
dotnet run --project lab0-task3
dotnet run --project lab0-task4
```
3. Edit only the `Program.cs` files in each task based on the instructions at the top of the file.
4. Commit and push your changes.
```bash
git add lab0-task1/Program.cs lab0-task2/Program.cs lab0-task3/Program.cs lab0-task4/Program.cs
git commit -m "Complete Lab 0 tasks"
git push origin main
```

### Option B: Download ZIP, work locally, then paste into GitHub
1. Download the repository ZIP from the Code menu on GitHub and extract it.
2. Open the folder in your editor.
3. For each task, run and edit locally:
```bash
cd lab0-task1
dotnet run
# edit Program.cs as instructed at the top comment, then run again
```
4. When done, open your repository in the browser. For each `Program.cs` in `lab0-task1` through `lab0-task4`:
   - Open the file, click the pencil icon, paste your updated code, and commit the change.

### Option C: Use the GitHub web editor only
1. Open your repository on GitHub.
2. For each folder `lab0-task1` through `lab0-task4`:
   - Open `Program.cs`, click the pencil icon, read the top comment, make the required edits, and commit.
3. Note: You cannot run code in the web editor. Use Option A or B if you want to test locally.

## Running and building
- From a task folder: `dotnet run`
- From the repo root: `dotnet run --project lab0-taskN` where N is 1–4
- Optional: `dotnet build` to check compilation for all projects

## What to edit
- Only edit these files:
  - `lab0-task1/Program.cs`
  - `lab0-task2/Program.cs`
  - `lab0-task3/Program.cs`
  - `lab0-task4/Program.cs`

## What to submit
- Ensure the four `Program.cs` files are committed and pushed to your repository.
- Verify on GitHub that your changes are present in `lab0-task1` through `lab0-task4`.


