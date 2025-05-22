# DatasetImporter – System Report

**Version:** v1.0  
**Author:** Samer Sakor  
**Date:** 5/21/2025
---

## 1. Introduction

### • Overview:

The `DatasetImporter` plugin is developed to simplify and automate the bulk import of dataset metadata into a CKAN instance.  
Its main objective is to allow CKAN administrators to upload a ZIP folder containing multiple JSON metadata files, each representing a dataset.  
The plugin then processes and inserts the datasets directly into the CKAN database and **reindexes** them to be immediately discoverable on the portal.

---

### • Key Features:

- **Bulk Import via ZIP**  
  Upload a ZIP file containing multiple JSON dataset metadata files.

- **Organization Assignment**  
  Assign all imported datasets to a selected CKAN organization.

- **Dataset Naming Prefix**  
  Automatically add a custom prefix to dataset names to prevent duplicates.

- **Repository Tagging**  
  Apply a unified repository name tag to all datasets for easier discovery.

- **Progress Tracking**  
  After submission, receive a unique status link to monitor the import process.

- **Admin-Only Access**  
  Plugin is restricted to CKAN system administrators for controlled usage.

- **Real-Time Feedback**  
  View current processing status and post-import log messages.

## 2. Installation

### • System Requirements:

To install and run the **DatasetImporter Plugin**, your system should meet the following requirements:

#### ○ Hardware:

| **Component** | **Minimum**            | **Recommended**                             |
|---------------|------------------------|---------------------------------------------|
| **CPU**       | Dual-core 2.0 GHz      | Quad-core 2.5+ GHz                          |
| **RAM**       | 4 GB                   | 8 GB or more                                |
| **Storage**   | 10 GB available        | 50+ GB SSD (for large dataset sets)         |
| **Network**   | Internet access (for setup) | Stable connection for large uploads   |

> **Note:** Performance depends on the number and size of datasets being imported.

#### ○ Software:

| **Component**         | **Version / Notes**                                                                 |
|------------------------|--------------------------------------------------------------------------------------|
| **Operating system**   | Linux-based system                                                                  |
| **CKAN**               | Version 2.9+ (tested with Docker-based CKAN)                                        |
| **Python**             | 3.8+ (used inside CKAN Docker container)                                            |
| **PostgreSQL**         | 9.6+ (CKAN’s default database backend)                                              |
| **Dependencies**       | `psycopg2`, `uuid`, `json`, `flask`, etc.                                           |
| **CKAN Plugin setup**  | Plugin must be cloned into CKAN extensions and enabled via `config`                |
| **Docker**             | Used to manage CKAN services and `reindexing`                                       |

> **Note:** Although CKAN is *not officially supported* on Windows, this plugin was successfully developed and tested on a Windows 10/11 machine using a Docker-based environment.  
> All services (PostgreSQL, CKAN, Solr, etc.) ran inside Linux containers.

To replicate the setup on Windows:

- Install Docker Desktop for Windows.
- Enable WSL2 integration (Ubuntu recommended)
- Clone and build CKAN using Docker Compose
- Mount the plugin inside the CKAN container using a volume

This method allows **Windows** users to develop and run CKAN plugins reliably in a containerized Linux environment, even though CKAN itself is not installed directly in Windows.

- **Installation Steps:**

**Step 1: Clone the Plugin Repository**
```bash
cd /srv/app/src
git clone https://github.com/SDM-TIB/ckanext-datasetimporter.git
```
### Step 2: Install the Plugin

```bash
cd ckanext-datasetimporter
pip install -e .
```
### Step 3: Enable the Plugin in CKAN

Edit your `ckan.ini` file (usually located at `/srv/app/ckan.ini` or `/etc/ckan/default/ckan.ini`) and add:

```ini
ckan.plugins = datasetimporter
```
You can add it alongside other existing plugins, just separate by spaces.

### Step 4: Add Required Folders

Make sure the following directories exist:

```bash
mkdir -p /srv/app/tmp
mkdir -p /srv/app/src/ckanext-datasetimporter/ckanext/datasetimporter/LOG
```
### Step 5: Add Interface Button

To show the "DatasetImporter" button in the UI, overwrite this file:  
`src/ckanext-gitImport/ckanext/gitimport/templates/snippets/add_dataset.html`

with the custom version provided in:  
`ckanext-datasetimporter/additions/add_dataset.html`

### Step 6: Restart CKAN

```bash
docker compose restart ckan
```
## 3. Getting Started

- **Launching the Plugin**:

Once the plugin is installed and CKAN has been restarted, only admin users will have access to the DatasetImporter interface.

  - **Access Instructions**:
    1. Login as an admin user in your CKAN instance.
    2. Navigate to the Datasets page.
    3. Locate the “DatasetImporter” button — usually placed near the “Add Dataset” or “Batch Import” buttons.
    4. Click the button to open the import form interface.

> **Note**: The form will not be visible to non-admin users. If accessed directly via URL, they will receive a 403 Forbidden error with a message prompting them to contact the site administrator.

- **Basic Configuration**:

Before using the plugin, ensure the following default settings are ready:

  - **Required Directory Structure**  
    The plugin expects a folder structure like:

    ```
    /srv/app/tmp/                              # Where uploaded zip files are temporarily stored
    ckanext-datasetimporter/
    └── LOG/                                   # Where process logs are written
    ```

    These directories are created automatically, but you can manually verify with:

    ```bash
    mkdir -p /srv/app/tmp
    mkdir -p /srv/app/src/ckanext-datasetimporter/ckanext/datasetimporter/LOG
    ```

  - **Default Behavior**:
    - Uploaded files are stored temporarily in `/srv/app/tmp`.
    - JSON files must be zipped before upload.
    - Each dataset inserted will:
      - Belong to the selected organization.
      - Use the given prefix as part of its dataset identifier.
      - Contain metadata fields like `repository_name`, `language`, and `publisher` as extras.
    - Datasets are indexed automatically at the end of the process.

## 4. Usage Guide

- **Main Functions**:

The DatasetImporter plugin allows admin users to upload and import datasets in bulk using a simple, guided form. Below are the core functionalities:

i) **Upload a ZIP Folder**  
   1. Use the upload field to select a `.zip` file from your local machine.  
   2. The ZIP file must contain one or more JSON metadata files for datasets.

ii) **Select an Organization**  
   1. Choose an organization from the dropdown list.  
   2. All imported datasets will be assigned to this organization.

iii) **Set a Dataset Name Prefix**  
   1. Enter a custom prefix (e.g., `govdata_`) that will be prepended to each dataset's identifier.  
   2. This ensures uniqueness across imported datasets.

iv) **Specify the Repository Name**  
   1. A repository name (e.g., Eurostat, GovData) is added to each dataset as a metadata field (`repository_name`).

v) **Submit and Process**  
   1. Upon clicking Submit, the upload is processed in the background.  
   2. A link will be displayed to track the status of the import.

vi) **Check Import Status**  
   1. Use the status link to monitor progress such as:  
      - How many datasets are being processed  
      - Which ones were successfully added  
      - Which ones were skipped (e.g., duplicates or errors)

- **Examples & Workflows**:

**Example Workflow: Importing Datasets from a Local Archive**

1. Prepare your JSON metadata files (one per dataset).  
2. Compress the files into a `.zip` archive (e.g., `mydata.zip`).  
3. Open the DatasetImporter form from the CKAN interface.  
4. Fill in:  
   a) Upload: `mydata.zip`  
   b) Organization: `YourOrganization`  
   c) Prefix: `projectX_`  
   d) Repository Name: `My Open Data Repo`  
5. Click Submit.  
6. After submission:  
   a) A link appears: `/datasetimporter/status?task=<your-task-id>`  
   b) Bookmark or revisit this link to check ongoing import progress.

## 5. Troubleshooting

- **Common Issues and Solutions**:

| Problem                                  | Possible Cause                                             | Solution                                                                 |
|------------------------------------------|------------------------------------------------------------|--------------------------------------------------------------------------|
| **Status page shows "Processing..." indefinitely** | Import thread may have failed silently                     | Check CKAN logs or `/ckanext/datasetimporter/LOG/views_log.txt` for error messages |
| **Only one dataset is imported from the ZIP**     | Plugin version might be outdated                           | Ensure you're using the latest version with the multi-file import fix     |
| **403 Forbidden Error**                           | User lacks admin privileges                                | Only `sysadmin` users can access the plugin. Login as an admin            |
| **No status link shown after submission**         | JavaScript may not be executing                            | Check that `form_logic.js` is correctly linked in `form.html` and accessible under `/public/js/` |
| **ZIP file rejected**                             | Uploaded file not a valid `.zip` archive                   | Ensure the uploaded file has `.zip` extension and valid compressed structure |
| **Datasets already exist**                        | Duplicate dataset names due to reused prefix or IDs        | Use a unique prefix each time, or ensure dataset identifiers are unique   |

- **Support**:

  -  **Email**: [samer.sakor@tib.eu](mailto:samer.sakor@tib.eu)  
  -  **GitHub issues**: [github.com/SDM-TIB/ckanext-datasetimporter/issues](https://github.com/SDM-TIB/ckanext-datasetimporter/issues)  
  -  **Documentation**: [System Documentation](https://github.com/SDM-TIB/ckanext-datasetimporter/wiki/System-Documentation)

## 6. Appendices

- **Glossary**:

| Term              | Definition                                                                 |
|-------------------|---------------------------------------------------------------------------|
| **CKAN**          | An open-source data management system used to publish, share, and manage datasets. |
| **Plugin**        | A modular extension to CKAN that adds specific functionality.              |
| **Sysadmin**      | A CKAN system administrator with full access privileges.                  |
| **Dataset**       | A collection of metadata and resources (e.g., files, links) published in CKAN. |
| **JSON**          | JavaScript Object Notation – a structured data format used to represent metadata. |
| **ZIP**           | A compressed file format used to package multiple JSON files for import.   |
| **Organization**  | A grouping entity in CKAN that owns datasets and manages permissions.      |
| **Prefix**        | A string added at the beginning of each dataset name to ensure uniqueness. |
| **Repository Name** | A descriptive label for the dataset source (e.g., “Eurostat 2024”).     |
| **Task ID**       | A unique identifier generated per import to track processing status.       |
| **Blueprint (Flask)** | A modular routing component used in CKAN to register custom routes (e.g., `/datasetimporter`). |
| **Status Page**   | A CKAN web page that displays real-time or static updates about the dataset import process. |
| **LOG Directory** | A folder (`LOG/`) inside the plugin where import logs and errors are written. |
