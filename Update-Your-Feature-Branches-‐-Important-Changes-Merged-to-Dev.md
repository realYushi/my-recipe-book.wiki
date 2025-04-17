Update Your Feature Branches - Important Changes Merged to Dev

**`make sure your local devlop branch is latest version`**

Please follow these steps to update your branch:

1.  **Switch to Your Feature Branch:**

    *   In your terminal, navigate to your project directory.
    *   Run the following command to switch to your feature branch:

        ```bash
        git checkout <your-feature-branch-name>
        ```

        (Replace `<your-feature-branch-name>` with the actual name of your branch, e.g., `feature/new-login`)

2.  **Merge the `devlop` Branch:**

    *   Run the following command to merge the `devlop` branch into your feature branch:

        ```bash
        git merge devlop
        ```

3.  **Resolve Conflicts (If Any):**

    *   If you see any messages about "merge conflicts," it means Git couldn't automatically combine some changes. You'll need to manually resolve these:
        *   Open the conflicting files in your code editor.
        *   Look for the special conflict markers: `<<<<<<<`, `=======`, `>>>>>>>`.
        *   Carefully edit the file to combine the changes you want to keep, removing the conflict markers.
        *   Save your changes.
        *   Run the following commands to stage the resolved files:

            ```bash
            git add <conflicted-file-name>
            ```

            (Replace `<conflicted-file-name>` with the name of the file you resolved.)
        *   Run the following command to proceed:

            ```bash
            git commit
            ```

            This will create a new commit incorporating change, it might automatically generate a message on the commit, so you need to save that and exit the commit terminal.

4.  **Push Your Updated Feature Branch:**

    *   Once you've resolved any conflicts (or if there were none), push your updated feature branch to the remote repository:

        ```bash
        git push origin <your-feature-branch-name>
        ```

That's it! Your feature branch is now up-to-date with the latest changes from `devlop`.

If you have any questions or encounter any problems, please don't hesitate to ask.