**How to Use the my-recipe-book Dev Container**

This document outlines the steps to set up and use the development container for the my-recipe-book project. This container provides a consistent and isolated development environment, ensuring that everyone on the team has the same tools and dependencies, regardless of their local operating system.

**Prerequisites:**

Before you begin, make sure you have the following installed and configured:

1.  **Git:** You'll need Git to clone the project repository.
2.  **Visual Studio Code (VS Code):** This is the code editor we'll be using.
3.  **Docker Desktop:** This provides the containerization technology.
4.  **(Optional but Recommended) GitHub Account:** If you use SSH keys for authentication. If you use HTTPS, this is less critical.

**Steps:**

1.  **Install Git:**

    *   **Windows:**
        *   Download the Git installer from [https://git-scm.com/download/win](https://git-scm.com/download/win).
        *   Run the installer. Accept the default options for most steps. During installation:
            *   Choose your preferred text editor (VS Code is a good option if prompted).
            *   Consider choosing "Git from the command line and also from 3rd-party software" for the PATH environment.
            *   Choose "Checkout as-is, commit as-is" for line ending conversions (unless you have a specific reason to choose differently).
    *   **macOS:**
        *   The easiest way is to use Homebrew: Open Terminal and run `brew install git`. If you don't have Homebrew, install it first from [https://brew.sh/](https://brew.sh/).
        *   Alternatively, you can download the installer from [https://git-scm.com/download/mac](https://git-scm.com/download/mac).
    *   **Linux (Debian/Ubuntu):**
        *   Open Terminal and run `sudo apt update && sudo apt install git`.
    *   **Linux (Fedora/CentOS/RHEL):**
        *   Open Terminal and run `sudo dnf install git` (or `sudo yum install git` on older versions).
    * **Verify Installation:** After installation, open a new terminal (or command prompt) and run `git --version`. You should see the installed Git version.

2.  **Install Visual Studio Code:**

    *   Download the VS Code installer from [https://code.visualstudio.com/](https://code.visualstudio.com/).
    *   Run the installer and follow the on-screen instructions.

3.  **Install Docker Desktop:**

    *   Download Docker Desktop from [https://www.docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop).
    *   Run the installer and follow the on-screen instructions.
        *   **Windows:** You may be prompted to enable WSL 2 (Windows Subsystem for Linux 2) features. Do so, as it provides better performance. You might need to restart your computer.
        *   **macOS:** You may need to grant Docker Desktop permissions in System Preferences > Security & Privacy.
        *   **Linux:** Docker Desktop is available for Linux, but often, installing the Docker Engine and Docker Compose directly is preferred for more control. If you're using Docker Desktop on Linux, follow the instructions on the Docker website carefully.  If you want to use the Docker Engine, follow the instructions for your distribution (e.g., [https://docs.docker.com/engine/install/ubuntu/](https://docs.docker.com/engine/install/ubuntu/) for Ubuntu).
    *   **Start Docker Desktop:** After installation, launch Docker Desktop. You should see a whale icon in your system tray (Windows) or menu bar (macOS).
    * **Verify Installation:** Open a terminal and run `docker --version` and `docker compose version` (or `docker-compose version` if you installed it separately). You should see the installed versions.

4.  **Clone the Repository:**

    *   Open a terminal (or command prompt).
    *   Navigate to the directory where you want to store the project. For example:
        ```bash
        cd Documents/Projects
        ```
    *   Clone the repository using the following command:
        ```bash
        git clone https://github.com/realYushi/my-recipe-book.git
        ```
        *   **Example (SSH):**
            ```bash
            git clone git@github.com:realYushi/my-recipe-book.git
            ```
            (You'll need to have set up SSH keys with GitHub for this to work).  If you authenticate with a username and password/token, use the HTTPS URL.

    *   Change into the project directory:
        ```bash
        cd my-recipe-book
        ```

5.  **Install the Dev Containers Extension in VS Code:**

    *   Open VS Code.
    *   Click on the Extensions icon in the Activity Bar on the side of the window (or press `Ctrl+Shift+X` / `Cmd+Shift+X`).
    *   Search for "Dev Containers" in the Extensions Marketplace.
    *   Find the extension published by "Microsoft" and click "Install".

6.  **Open the Project in the Dev Container:**

    *   With the project directory open in VS Code (File > Open Folder... and select the `my-recipe-book` folder you just cloned).
    *   You have several options to open the project in the container:
        *   **Automatic Prompt (Recommended):** VS Code should detect the `.devcontainer` folder and display a notification in the bottom-right corner: "Folder contains a Dev Container configuration file. Reopen to develop in a container." Click "Reopen in Container".
        *   **Command Palette:**
            *   Press `Ctrl+Shift+P` (Windows/Linux) or `Cmd+Shift+P` (macOS) to open the Command Palette.
            *   Type "Dev Containers: Reopen in Container" and select the command.
        *   **Remote Explorer:**
            *   Click on the Remote Explorer icon in the Activity Bar (it looks like a plug).
            *   Under "Dev Containers", you should see your project listed. Right-click on it and choose "Reopen in Container".

    *   The first time you open the project in a container, VS Code will build the Docker image defined in `.devcontainer/devcontainer.json`. This may take several minutes, depending on the complexity of the image and your internet connection. Subsequent openings will be much faster.

    *   Once the container is built and running, VS Code will connect to it. The status bar at the bottom-left of the VS Code window will show "Dev Container: my-recipe-book" (or similar). You are now working inside the container!

7.  **Working Inside the Container:**

    *   **Terminal:** The integrated terminal in VS Code (`Ctrl+`` ` / `Cmd+`` `) will be connected to the container. Any commands you run here will execute within the container's environment.
    *   **Extensions:** You may need to install VS Code extensions *inside* the container. The `devcontainer.json` file can specify extensions to be installed automatically. If you need others, install them as you normally would, and they'll be available within the container. They won't affect your local VS Code installation.
    *   **Files:** Your project files are mounted into the container, so any changes you make are reflected in both the container and your local filesystem.
    *  **Stopping the Container:** close the VS-code window, it will auto stop the container.

**Troubleshooting:**

*   **Docker Desktop Not Running:** Ensure Docker Desktop is running and the whale icon is visible in your system tray/menu bar.


