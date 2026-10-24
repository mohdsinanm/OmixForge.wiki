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

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/8d7427a9-f60a-46c0-a5ed-366e2c999a6f"/>


When you open OmixForge, you will be presented with an **Access Mode** screen:
*   **Public Mode**: Standard mode for general usage. No authentication required.
*   **Private Mode**: Intended for shared/secure environments. Requires pre-configured user credentials. Only one private profile is allowed per application
*   User can not recover the password in case it lost, Also all the data encrypted can not be recovered. Please ensure that you always remeber the password.

*Most users should select **Public Mode**.*

### Interface Overview
*   **Sidebar**: Navigation menu on the left (can be toggled). Access Dashboard, Sample Prep, Status, etc.
*   **Main Area**: Displays the active feature.
*   **Toolbar**: Quick actions like toggling the sidebar.


<img width="1366" alt="image" src="https://github.com/user-attachments/assets/6b2db37c-06b2-446c-ac49-9cb9e807a2ac" />


---

## Pipeline Management

The **Pipeline Dashboard** is your command center.

### Importing Pipelines
1.  Click the **Import** tab.
2.  **Refresh List**: Click the **Refresh Pipelines** button to fetch the latest list of pipelines from `nf-core`.
3.  **Select Pipeline**: Use the dropdown menu to select a pipeline (e.g., `rnaseq`).
4.  **Verify & Import**: Review the pipeline details (description, topics) that appear. Click **Import Pipelines** to download it.

<img width="1366" alt="image" src="https://github.com/user-attachments/assets/7eb98da2-15d2-49c8-bbbe-3a8a3abce007" />


### Managing Local Pipelines
1.  Click the **Pipeline** tab.
2.  You will see a list of all imported pipelines.
3.  Selecting a pipeline loads its details.
4.  You can use delete button to remove the pipeline

<img width="1366"  alt="image" src="https://github.com/user-attachments/assets/6eda2dad-9e82-4c62-806d-261e45480a16" />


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

<img width="1366" alt="image" src="https://github.com/user-attachments/assets/87779276-ffb2-4946-bee3-714ea1d4d911" />

 
## Fastq Download
<img width="1366" alt="image" src="https://github.com/user-attachments/assets/bb5dc13a-ee03-4f0d-832e-e11a987a2ff6" />

The ENA FASTQ Downloader is a built-in tool in OmixForge that lets you:
- Fetch FASTQ files from the European Nucleotide Archive (ENA)
- Download multiple files in parallel without blocking the UI
- Track download progress in real-time

## How to Use

### 1. Open the Tool
In OmixForge, go to **Samples** → **ENA Fastq Downloader** tab

### 2. Enter Your Accession
1. **Paste or Upload Accession Lists** - Users can paste SRR/ERR/DRR accession numbers directly or upload a file
2. **Fetch Metadata from ENA API** - Retrieves FASTQ file information for each accession
3. **View Fetch Results** - See successful and failed accessions with error details
4. **Download Files in Parallel** - Non-blocking parallel downloads of FASTQ files using PyQt6 threads
5. **Track Progress** - Real-time progress updates for downloads
6. **Consolidate Downloads** - All files downloaded to a single user-selected folder
ons
There are two ways to provide accession numbers:

**Option A: Paste directly**
```
Click in the text area and paste your accession numbers:
SRR10376955
SRR10376956
SRR10376957
```

**Option B: Upload a file**
```
1. Click "Upload File"
2. Select a .txt or .csv file containing accession numbers
3. Each accession on its own line
```

### 3. Fetch Accession Data
1. Click **"Fetch Accessions"** button
2. You'll see a loading spinner showing progress
3. The system queries the ENA API for each accession

### 4. Review Results
After fetching completes, you'll see two tables:

**Successful Results Table:**
- Shows all successfully fetched accessions
- Displays sample info, organism name, and number of files
- Status shows ✓ for ready to download

**Failed Results Table:**
- Shows any accessions that failed to fetch
- Displays the reason for failure
- You can retry with just those accessions if needed

### 5. Select Download Folder
1. Click **"Select Download Folder"**
2. Choose where to save all the FASTQ files
3. The path will be displayed in the UI

### 6. Download Files
1. Click **"Download All Files"**
2. A progress bar shows download progress
3. Individual file statuses appear (✓ for success, ✗ for failure)
4. When complete, all files are in your selected folder

## Accession Number Formats

The tool supports these accession types:
- **SRR**: NCBI Sequence Read Archive
- **ERR**: ENA Run Accessions
- **DRR**: DDBJ Run Accessions

Examples:
```
SRR10376955
SRR10376956
ERR123456
DRR654321
```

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

<img width="1366" alt="image" src="https://github.com/user-attachments/assets/b2b77d12-6e3f-4094-91f4-aceb1300b2df" />


---

## Monitoring & Results

Swtich to the **Pipeline Status** page.

*   **Status List**: Shows active and completed runs.
*   **Logs**: Select a run to view its live execution log. This mimics the terminal output of Nextflow.
*   **Outputs**: Once a run is finished (or even during), you can find the results in the `outdir` you specified.

<img width="1366" alt="image" src="https://github.com/user-attachments/assets/30215388-06c2-4ade-b9c3-da0ec65af79e" />

<img width="1366"  alt="image" src="https://github.com/user-attachments/assets/e3fce85d-c6b1-4f7a-96b5-6d76021dae4b" />

---

## Private Mode & Encryption

OmixForge offers a **Private Mode** for scenarios where data security is paramount.

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/a9384213-b176-463e-b96d-7e5d952cf6a1" />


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

<img width="1366" alt="image" src="https://github.com/user-attachments/assets/6ddbebee-7bb9-4734-9cff-7f0436471b6a" />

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
