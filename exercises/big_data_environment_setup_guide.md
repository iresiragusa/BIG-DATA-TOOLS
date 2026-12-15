# Big Data: Environment & Database Setup Guide

This guide walks you through setting up your local Python development environment in Visual Studio Code and configuring a cloud database cluster in MongoDB Atlas.

---

## Part 1: Installing Python and Visual Studio Code

### 1. Installing Python
Ensure you install **Python 3.10 or higher**.

*   **Windows:**
    1. Go to the official [Python Downloads page](https://www.python.org/downloads/windows/).
    2. Download the latest Windows Installer (64-bit).
    3. Run the installer. **CRITICAL:** Check the box that says **"Add python.exe to PATH"** at the bottom of the installation window before clicking **Install Now**.
*   **macOS:**
    1. Go to the official [Python Downloads page](https://www.python.org/downloads/macos/) and download the macOS 64-bit universal2 installer (or install via Homebrew using `brew install python`).
    2. Run the `.pkg` file and follow the on-screen instructions.
*   **Linux (Ubuntu/Debian):**
    Open your terminal and run:
    ```bash
    sudo apt update
    sudo apt install python3 python3-pip python3-venv -y
    ```

### 2. Installing Visual Studio Code (VS Code)
1. Navigate to the [Visual Studio Code Download page](https://code.visualstudio.com/).
2. Download the installer for your operating system:
   * **Windows:** `.exe` installer (User Installer is recommended).
   * **macOS:** `.zip` file (drag the extracted `Visual Studio Code.app` into your `Applications` folder).
   * **Linux:** `.deb` (for Debian/Ubuntu) or `.rpm` (for Fedora/RHEL). Install on Ubuntu via terminal using:
     ```bash
     sudo apt install ./<file>.deb
     ```

---

## Part 2: Setting Up Your Workspace & Extensions in VS Code

1. **Open VS Code:** Launch Visual Studio Code from your Start Menu, Applications folder, or terminal (`code`).
2. **Open a Folder:**
   * Click **File > Open Folder...** from the top menu bar (or use the shortcut `Ctrl+K Ctrl+O` on Windows/Linux, `Cmd+K Cmd+O` on macOS).
   * Navigate to your **Desktop** (or preferred workspace directory).
3. **Create the `bigdata` Folder:**
   * Inside the file dialog window, click the **New Folder** icon.
   * Name the folder `bigdata`.
   * Select the `bigdata` folder and click **Select Folder** (or **Open**).
   * If prompted *"Do you trust the authors of the files in this folder?"*, check the box and click **Yes, I trust the authors**.
4. **Install Required Extensions:**
   * Click the **Extensions** icon on the left sidebar (or press `Ctrl+Shift+X` / `Cmd+Shift+X`).
   * Search for and install the following official Microsoft extensions:
     * **Python** (this automatically includes **Pylance** for code intelligence and autocomplete).
     * **Jupyter** (this provides notebook support inside VS Code).

---

## Part 3: Creating a Notebook, Virtual Environment (`venv`), and Kernel

The easiest way to create a virtual environment (`venv`) and configure your Jupyter kernel is directly through the VS Code graphical interface:

1. **Create a New Python Notebook:**
   * In the VS Code **Explorer** panel (top-left icon), hover over the `BIGDATA` folder name and click the **New File** icon.
   * Name the file `notebook.ipynb` and press **Enter**.
2. **Create the Virtual Environment via Select Kernel:**
   * In the top-right corner of the newly opened notebook editor, click **Select Kernel**.
   * Select **Python Environments...** from the dropdown menu.
   * Click **+ Create Python Environment** at the top of the list.
   * Choose **Venv** (creates a `.venv` virtual environment inside your `bigdata` folder).
   * Select your global Python interpreter (e.g., `Python 3.12.x`) from the list.
   * Wait a moment while VS Code automatically builds your `.venv` folder.
3. **Install `ipykernel` via Popup:**
   * Once the environment is created and selected, try running an empty code cell or wait for VS Code to detect the new kernel.
   * A popup notification will appear in the bottom-right corner stating: *"Running cells with '.venv (Python 3.x.x)' requires the ipykernel package."*
   * Simply click **Install** on the popup, and VS Code will automatically download and configure `ipykernel` for you.

> **Important Note on Notebooks:** Jupyter notebooks rely on a background kernel process that holds variables and state in memory. Notebooks can easily "break" or get stuck (for example, after installing new packages, running out of memory, or executing cells out of order). Whenever a cell hangs, throws unexpected import errors, or behaves strangely, click the **Restart** button in the top notebook toolbar (or **Clear All Outputs** and re-run your cells from the top).

---

## Part 4: Installing and Importing `pandas`

1. **Download `pandas`:**
   * You can install packages directly inside a notebook cell using the `!pip` magic command, which ensures it installs into your active `.venv` kernel.
   * Create a code cell, type the following command, and run it (`Shift + Enter`):
     ```python
     !pip install pandas
     ```
   * *(Note: After installing a new library via `!pip`, it is good practice to click **Restart** on the notebook toolbar).*

2. **Import `pandas` in a New Code Cell:**
   * Click the **+ Code** button to create a new code cell.
   * Type the following Python code:
     ```python
     import pandas as pd

     print(f"Pandas version: {pd.__version__}")
     ```
   * Run the cell by clicking the **Play** icon to the left of the cell (or pressing `Shift + Enter`).

---

## Part 5: Setting Up MongoDB Atlas

MongoDB Atlas provides a free cloud-hosted MongoDB database loaded with standard sample datasets (such as `sample_mflix`).

### 1. Create a MongoDB Atlas Account
1. Go to the [MongoDB Atlas Registration Page](https://www.mongodb.com/cloud/atlas/register).
2. Sign up using your email address (or sign in with Google/GitHub).
3. Complete the short onboarding questionnaire (e.g., select *Learning MongoDB* as your goal and *Python* as your preferred language).

### 2. Create a Free Cluster with Sample Data
1. On the **Deploy your database** screen, select the **M0 (Free)** tier.
2. Choose a Cloud Provider (e.g., **AWS**) and a **Region** geographically close to you (e.g., Milan `eu-south-1` or Frankfurt `eu-central-1`).
3. Give your cluster a name (e.g., `Cluster0`) and click **Create Deployment**.
4. **Create a Database User:**
   * A security modal will pop up. Enter a **Username** and **Password** (avoid special characters like `@`, `:`, or `/` in the password, as they require URL encoding later).
   * **Save this password** somewhere safe, then click **Create Database User**.
5. **Load Sample Data:**
   * Once your cluster is provisioned on the **Clusters** overview page, click the **`...` (More)** button next to your cluster name (`Cluster0`).
   * Select **Load Sample Dataset** from the dropdown menu, flag **Select all**  and confirm.
   * Wait a few minutes until the sample datasets (like `sample_restaurants`, `sample_mflix`, and `sample_supplies`) finish loading.

### 3. Add Your Current IP Address
By default, MongoDB Atlas blocks all external connections for security. You must whitelist your IP address:
1. In the left-hand navigation sidebar under the **Security** section, click **Network Access**.
2. Click the green **+ ADD IP ADDRESS** button.
3. Click **ADD CURRENT IP ADDRESS** (it will automatically detect your public IP).
   * *(Optional)* If you are working from dynamic networks (like university Wi-Fi or mobile hotspots), you can click **ALLOW ACCESS FROM ANYWHERE** (`0.0.0.0/0`) for convenience during coursework, though restricting to your current IP is best practice.
4. Click **Confirm** and wait until the status changes from *Pending* to *Active*.

### 4. Get Your Connection String
1. Return to the **Database** tab in the left-hand sidebar.
2. Click the **Connect** button next to your cluster (`Cluster0`).
3. Under *Connect to your application*, select **Drivers** (or **Compass** if using the desktop GUI).
4. Set the Driver to **Python** and select your version (e.g., `3.12 or later`).
5. Copy the generated **Connection String**, which will look similar to this:
   ```text
   mongodb+srv://<username>:<db_password>@cluster0.xxxxx.mongodb.net/?retryWrites=true&w=majority&appName=Cluster0
   ```
6. **Important:** When using this string in your Python code (with `pymongo`), remember to replace `<db_password>` with the actual password you created in Step 2 (removing the `<` and `>` angle brackets). In the previous menu, if you flag 