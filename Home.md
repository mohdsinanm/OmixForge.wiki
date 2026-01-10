# OmixForge 

Welcome to the **OmixForge** Wiki! This guide provides detailed instructions on how to install, configure, and use OmixForge for your bioinformatics workflows.

---

## Table of Contents

1.  [Installation & Setup](#installation--setup)
2.  [Getting Started](#getting-started)
3.  [Pipeline Management](#pipeline-management)
4.  [Sample Preparation](#sample-preparation)
5.  [Running Workflows](#running-workflows)
6.  [Monitoring & Results](#monitoring--results)
7.  [Private Mode & Encryption](#private-mode--encryption)
8.  [Plugins & Settings](#plugins--settings)
9.  [Troubleshooting](#troubleshooting)

---

## Installation & Setup

### System Requirements
*   **OS**: Linux (Ubuntu 20.04+ or Debian 11+ recommended).
*   **RAM**: Minimum 8GB (16GB+ recommended for heavy pipelines).
*   **Disk**: Sufficient space for Docker images and pipeline outputs.

### Dependencies
OmixForge orchestrates other tools, so you need them installed first:

1.  **Docker**: functionality relies on containerization.
    *   [Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
    *   *Tip*: Ensure your user is in the `docker` group (`sudo usermod -aG docker $USER`) so you don't need `sudo` to run containers.
2.  **Nextflow**: The workflow runner.
    *   [Install Nextflow](https://www.nextflow.io/docs/latest/getstarted.html)
    *   Ensure `nextflow` is in your system `$PATH`.

### Installing OmixForge

#### Option A: Debian Package (Recommended for Users)
1.  Download the `.deb` file from the latest release.
2.  Open a terminal and run:
    ```bash
    sudo dpkg -i omixforge_1.0.0_amd64.deb
    ```
3.  OmixForge will now appear in your system's application menu.

#### Option B: From Source (For Developers)
See the [README](README.md#for-developers-source) for instructions on setting up with Poetry.

---

## Getting Started

### First Launch

<img width="1366" height="734" alt="image" src="https://github.com/user-attachments/assets/6afbf203-d701-4bef-a99f-adca728dd77f" />


When you open OmixForge, you will be presented with an **Access Mode** screen:
*   **Public Mode**: Standard mode for general usage. No authentication required.
*   **Private Mode**: Intended for shared/secure environments. Requires pre-configured user credentials. Only one private profile is allowed per application
*   User can not recover the password in case it lost, Also all the data encrypted can not be recovered. Please ensure that you always remeber the password.

*Most users should select **Public Mode**.*

### Interface Overview
*   **Sidebar**: Navigation menu on the left (can be toggled). Access Dashboard, Sample Prep, Status, etc.
*   **Main Area**: Displays the active feature.
*   **Toolbar**: Quick actions like toggling the sidebar.

<img width="1366" height="734" alt="image" src="https://github.com/user-attachments/assets/90332ed5-4969-4c23-873f-91b112a3dff8" />


---

## Pipeline Management

The **Pipeline Dashboard** is your command center.

### Importing Pipelines
1.  Click the **Import** tab.
2.  **Refresh List**: Click the **Refresh Pipelines** button to fetch the latest list of pipelines from `nf-core`.
3.  **Select Pipeline**: Use the dropdown menu to select a pipeline (e.g., `rnaseq`).
4.  **Verify & Import**: Review the pipeline details (description, topics) that appear. Click **Import Pipelines** to download it.

<img width="1366" height="734" alt="image" src="https://github.com/user-attachments/assets/afbb09b0-9d7a-4a4e-8fd1-db03e073c305" />


### Managing Local Pipelines
1.  Click the **Pipeline** tab.
2.  You will see a list of all imported pipelines.
3.  Selecting a pipeline loads its details.
4.  You can use delete button to remove the pipeline

<img width="1366" height="734" alt="image" src="https://github.com/user-attachments/assets/c137ba00-9cc1-423f-843a-4af9dc7f7ae5" />

---

## Sample Preparation

The **Sample Prep** page is a powerful tool to generate the CSV files (sample sheets) required by most Nextflow pipelines.

### Features
*   **Spreadsheet View**: Edit cells directly just like Excel.
*   **Add/Remove Rows/Cols**: Use the buttons at the top to modify the grid structure.
*   **Header Editing**: specialized headers? Click the column header to rename it.

### Auto-Discovery (Load files from Dir)
This is the "magic" button for loading raw data:
1.  Click **Load files from Dir**.
2.  Select the folder containing your FASTQ or FASTA files.
3.  OmixForge scans the folder recursively.
4.  **Pair Detection**: It automatically detects paired-end reads (e.g., `_R1`/`_R2`, `_1`/`_2`) and groups them into a single row.
5.  **Populate**: The table fills with `sample`, `fastq_1`, and `fastq_2` columns.

### Saving
1.  Click **Save as CSV**.
2.  Choose a location. This CSV file path will be used when launching a pipeline.

<img width="1366" height="734" alt="image" src="https://github.com/user-attachments/assets/ef6bee47-65f4-4e64-b90a-7d071d8465d7" />

---

## Running Workflows

1.  Navigate to **Pipeline Dashboard** > **Pipeline**.
2.  Select your desired pipeline. Click `Run` to open up the launch form.
3.  **Form Configuration**:
    *   OmixForge reads the `nextflow_schema.json` of the pipeline to generate a dynamic form.
    *   **Input**: Browse and select the CSV file you created in Sample Prep.
    *   **Outdir**: Select where results should be saved.
    *   **Parameters**: Adjust other settings (genome version, trimmers, aligners) as needed.
4.  **Profile**: Select a configuration profile (e.g., `docker`, `singularity`, `test`).
    *   *Note*: Ensure you select `docker` if you don't have specialized HPC config.
5.  Click **Launch**.
6.  Once the pipeline is started you can not run the same pipeline, You can run a different pipeline.
7.  User can press `Cancel` to cancel the run

<img width="1366" height="734" alt="image" src="https://github.com/user-attachments/assets/32b19742-f556-4784-8bf1-fcd0c648d0a5" />


---

## Monitoring & Results

Swtich to the **Pipeline Status** page.

*   **Status List**: Shows active and completed runs.
*   **Logs**: Select a run to view its live execution log. This mimics the terminal output of Nextflow.
*   **Outputs**: Once a run is finished (or even during), you can find the results in the `outdir` you specified.

<img width="1366" height="734" alt="image" src="https://github.com/user-attachments/assets/5b53c1d4-f41a-4741-9a9a-8f1bd8ef7b1e" />

<img width="1366" height="734" alt="image" src="https://github.com/user-attachments/assets/aba13e7d-982f-4d5a-b07f-1bdf0deeea01" />

---

## Private Mode & Encryption

OmixForge offers a **Private Mode** for scenarios where data security is paramount.

<img width="1366" height="734" alt="image" src="https://github.com/user-attachments/assets/a9384213-b176-463e-b96d-7e5d952cf6a1" />


### How it Works
*   **Authentication**: Users must create an account (Username & Password) on the initial run.
*   **Encryption**: All run output files and authentication data are encrypted using **Fernet (AES-128)** encryption if you run any pipeline in `Private` mode.
*   **Important**: If you lose your password, your data cannot be recovered.

### Decrypting Files
If you are in Private Mode, your output files will be saved with an `.enc` extension. To access the raw data outside of OmixForge (which handles decryption automatically),
- Open the result tab
- Click the encrypted file
- Press `Decrypt` button this will start the process of decryption

---

## Plugins & Settings

### Plugin Store
Extend OmixForge with community plugins.
1.  Go to **Plugin Store** in the sidebar.
2.  Browse available plugins (e.g., visualization tools, specialized calculators).
3.  Click **Install**.
4.  Installed plugins appear in the **Plugins** section of the sidebar.
5.  To remove the installed plugin, click `manage` tab in the Plugin Store menu, Click the installed plugin
6.  Press `Remove` to delete the plugin

<img width="1366" height="734" alt="image" src="https://github.com/user-attachments/assets/3281c1c6-9d79-4d7f-9832-97175474fc9f" />

---

## Troubleshooting

### "Docker not found"
*   Ensure Docker is running (`sudo systemctl start docker`).
*   Ensure your user is in the `docker` group.

### "Pipeline failed immediately"
*   Check the **Logs** in the Status page.
*   Common error: missing input file. Verify your CSV path is correct.

### "UI unresponsive"
*   Nextflow can be resource-intensive. If your system is out of RAM, the UI might lag. Try reducing the number of parallel processes in the pipeline settings.

---
*OmixForge is an open-source project. If you encounter bugs, please file an issue on our GitHub repository.*
