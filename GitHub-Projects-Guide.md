1. [Creating a board](#creating-a-board)
2. [Handling boards and user stories](#handling-boards-and-user-stories)
    1. [Renaming columns](#renaming-columns)
    2. [Creating a user story](#creating-a-user-story)
    3. [Adding a task to a user story or issue](#adding-a-task-to-a-user-story-or-issue)
3. [Linking a user story or issue to a repository](#linking-a-user-story-or-issue-to-a-repository)
4. [Creating a branch from a User Story](#creating-a-branch-from-a-user-story)
	1. [Creating the branch](#creating-the-branch)
	2. [Fetching, pulling and pushing](#fetching-pulling-and-pushing)
	3. [Pull request and merging](#pull-request-and-merging)

## Creating a board
- Go to the "Projects" tab in your organization.
- Click on "New Project".
- When choosing a template, on the left-hand side click on "board".
- Give the project a name.
- Click "Create project".
<details>
<summary>GIF showing the process (click me)</summary>
<h3>Creating the board</h3>
<img src="https://i.imgur.com/YA3DPqf.gif" />
</details>

## Handling boards and user stories

### Renaming columns
- On your column you want to rename, press the ellipsis icon on the right.
- Press the "Edit details" button.
- Rename your column.
- Choose a colour (optional).
- Add a description (optional).
- Click "Save".

<details>
<summary>GIF showing the process (click me)</summary>
<h3>Renaming Columns</h3>
<img src="https://i.imgur.com/BvoZOGC.gif" />
</details>

### Creating a user story 
- Press the + icon at the bottom of a column.
- Enter the name of your user story.
- Press enter.

<details>
<summary>GIF showing the process (click me)</summary>
<h3>Creating a user story</h3>
<img src="https://i.imgur.com/AoACTia.gif" />
</details>

### Adding a task to a user story or issue
- Click on an existing user story to open it.
- Click edit.
- To create a task write `- [ ] TaskText`. <br /> 

<details>
  <summary>GIF showing the process (click me)</summary>
  <img src="https://i.imgur.com/8oOvtEJ.gif" />
</details>

### Adding labels and assigning people to an issue
- Open an issue, either from a board or the issues section.
- Press on the cogwheel next to Assignees to see a list of people you can assign the issue to. You may also enter someone's username to search for them.
- Press on the cogwheel next to Labels to see a list of labels that describes the issue. (for example, is it a bug? is it documentation) You may also search, add or edit any of the labels.

<details>
  <summary>GIF showing the process (click me)</summary>
  <img src="https://i.imgur.com/J0hKwAo.gif" />
</details>

More info about markup: <a href="https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax">Link to GitHub projects formatting</a>

## Linking a user story or issue to a repository
- Click on the three dots "..." next to the user story.
- Click on "Convert to issue".
- Select the repository you would like to set the issue to.
- Click on the user story again to open the issue.
<details>
  <summary>GIF showing the process (click me)</summary>
  <img src="https://i.imgur.com/Q0KpQBx.gif" />
</details>

## Creating a branch from a User Story
### Creating the branch
- On the GitHub Project board, pick the user story (issue).
- On the right sidebar of the issue, click "Create a branch" under Development.
- Make sure there aren't any special letters in the branch name (such as åäö).
- Press "Create branch" (make sure you have a branch source, like a main branch).
- Copy the snippet and open CMD, Visual Studio Code or the IDE of your choice.
### Fetching, pulling and pushing
- **Visual Studio Code/Terminal**: 
	- If you have not cloned the repository then: Open the terminal, enter `git clone GITURL`, `GITURL` being the url to the repository and a ".git" at the end of it. For example: `git clone https://github.com/KYH-Net23/testrepo.git`. Then finally pull the repository with `git pull`.
	- Paste the snippet into the terminal. (`fetch` and `checkout`)
	- Make sure you're on the correct branch, you can find the branch you're on at the bottom left of the visual studio window, or by typing `git branch` into the terminal.
	- Commit `git commit -m "commit text" and push `git push` whenever you're done.
- **Visual Studio**:
	- If you have not cloned the repository then: Open Visual Studio and press "Clone a repository", enter the repo url you get from the repository by clicking on the green "Code" button OR press "Open with Visual Studio" to skip the extra steps.
	- If you need to swap branches, press on the branch icon on the bottom right of the Visual Studio window (left of the repo icon with the repo name) and select the branch.
	- Open "Git Changes" and press the "Pull" icon which is an arrow pointing down. Alternatively, you can press the "Git" tab on the top and press "Pull".
	- Enter a commit message and press "Commit All and Push" when you're done.
	- You might get a notification in Visual Studio asking if you want to make a pull request afterwards.
### Pull request and merging
- When you're done and have pushed to your branch, open the repository on GitHub and you should see a button where you can compare and create a pull request. Click the button.
- Edit and add titles and description as you see fit.
- Press Create pull request.
- Wait for the system to check if there are no issues, if everything is okay, press merge.
- Delete the branch if you want to.
### Done
- If you open the backlog board, you should see that the issue will be in the "Done" or "Completed" column.

<details>
  <summary>GIFs and images showing the process (click me)</summary>
  <h3>Creating the branch</h3>
  <img src="https://i.imgur.com/qRkcJ87.gif" />
  <details>
	<summary><h3>Fetching, pulling and pushing with VSC/Terminal (click me)</h3></summary>
	<img src="https://i.imgur.com/qfcw1V6.gif" />
  </details>
  <details>
	<summary><h3>Visual Studio cloning and pulling (click me)</h3></summary>
	<img src="https://i.imgur.com/xNyVzpz.png" />
	<img src="https://i.imgur.com/VjPr8Gc.gif" />
	<h3>Swapping branch on Visual Studio</h3>
	<img src="https://i.imgur.com/cUsDRBq.gif" />
  </details>
  <h3>Pull request and merging</h3>
  <img src="https://i.imgur.com/ffajigy.gif" />
  <h3>User story is set to "Done"</h3>
  <img src="https://i.imgur.com/pR5roXi.png" />
</details>