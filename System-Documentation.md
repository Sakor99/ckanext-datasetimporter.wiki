# DatasetImporter – System Report

**Version:** v1.0  
**Author:** Samer Sakor  
**Date:** 5/21/2025
---

## 1. Technical Overview

### ● Purpose

The **DatasetImporter** plugin is developed to simplify and automate the bulk import of dataset metadata into a **CKAN** instance. Its main objective is to allow CKAN administrators to upload a **ZIP folder** containing multiple **JSON metadata files**, each representing a dataset. The plugin then processes and inserts the datasets directly into the CKAN database and **reindexes** them to be immediately discoverable on the portal.

This tool helps:

- Reduce manual dataset entry  
- Ensure consistent metadata formatting  
- Speed up the onboarding of external repositories  
- Enforce controlled access, allowing only authorized administrators to perform imports

### ● Architecture

The plugin follows a **modular architecture** built around **CKAN’s extensibility system**. Below is an overview of the main components:

<img src="https://github.com/user-attachments/assets/7e6a9f8e-61a6-4831-9f50-a0672035c26e" width="600">




#### Key Components:

- **HTML Form (`form.html`)**: Collects user input (ZIP, organization, prefix, repository name).
- **JavaScript Logic (`form_logic.js`)**: Manages frontend interaction and task tracking.
- **`views.py`**: Flask endpoints to handle uploads, processing, and status tracking.
- **`insert.py`**: Core logic to parse JSON files, generate CKAN-compliant metadata, and insert datasets into the database.
- **CKAN CLI Call**: Triggers a reindex after import.

The plugin runs dataset processing in a **background thread** and uses a **simple in-memory status-tracking dictionary** to allow users to check the progress via a generated status link.

## 2. System Requirements

- **Hardware:**

| **Component** | **Minimum**                | **Recommended**                            |
|---------------|----------------------------|--------------------------------------------|
| **CPU**       | Dual-core 2.0 GHz          | Quad-core 2.5+ GHz                         |
| **RAM**       | 4 GB                       | 8 GB or more                               |
| **Storage**   | 10 GB available            | 50+ GB SSD (for large dataset sets)        |
| **Network**   | Internet access (for setup)| Stable connection for large uploads        |

> **Note:** Performance depends on the number and size of datasets being imported.

- **Software:**

| **Component**         | **Version / Notes**                                                                 |
|-----------------------|--------------------------------------------------------------------------------------|
| **Operating system**  | Linux-based system                                                                  |
| **CKAN**              | Version 2.9+ (tested with Docker-based CKAN)                                        |
| **Python**            | 3.8+ (used inside CKAN Docker container)                                            |
| **PostgreSQL**        | 9.6+ (CKAN’s default database backend)                                              |
| **Dependencies**      | `psycopg2`, `uuid`, `json`, `flask`, etc.                                           |
| **CKAN Plugin setup** | Plugin must be cloned into CKAN extensions and enabled via `config`                |
| **Docker**            | Used to manage CKAN services and `reindexing`                                       |

> **Note:** Although CKAN is *not officially supported* on Windows, this plugin was successfully developed and tested on a **Windows 10/11** machine using a **Docker-based environment**.  
> All services (PostgreSQL, CKAN, Solr, etc.) ran inside Linux containers.

### To replicate the setup on Windows:

- Install **Docker Desktop** for Windows  
- Enable **WSL2 integration** (Ubuntu recommended)  
- Clone and build **CKAN using Docker Compose**  
- Mount the plugin inside the CKAN container using a **volume**

> This method allows Windows users to develop and run CKAN plugins reliably in a **containerized Linux environment**, even though **CKAN itself is not installed** directly in Windows.

## 3. Installation Details

- **Deployment:**

There are two main methods to deploy the `ckanext-datasetimporter` plugin:

---

### A. Development Installations *(Recommended for testing and contributions)*

1. Clone the plugin into your CKAN extensions directory:
    ```bash
    git clone https://github.com/SDM-TIB/ckanext-datasetimporter ckanext-datasetimporter
    ```

2. Navigate to the plugin folder and install in editable mode:
    ```bash
    cd ckanext-datasetimporter
    pip install -e .
    ```

3. Add `datasetimporter` to the list of enabled plugins in your CKAN config file:
    ```ini
    ckan.plugins = datasetimporter
    ```

4. Restart CKAN:
    ```bash
    docker compose restart ckan
    ```

5. Make sure the following directories exist (create if not):
    ```
    /srv/app/tmp                       # For temporary file storage
    ckanext/datasetimporter/LOG/
    ```

---

### B. Docker Compose Integration *(Preferred in production)*

- Integrate the plugin into your existing Docker-based CKAN stack  
- Copy the plugin to the container volume  
- Use the following to run CKAN commands from inside the container:
  ```bash
  docker-compose exec ckan
### • Configuration Files:

| **File**             | **Location**                                                                 | **Description**                                                             |
|----------------------|------------------------------------------------------------------------------|-----------------------------------------------------------------------------|
| `ckan.ini`           | `/etc/ckan/default/ckan.ini`  <br> or `ckan/config/ckan.ini`                 | Main CKAN configuration file. Add `"datasetimporter"` to `ckan.plugins`    |
| `views.py`           | `ckanext/datasetimporter/views.py`                                           | Defines the form route, logic, and access control                          |
| `insert.py`          | `ckanext/datasetimporter/logic/insert.py`                                    | Contains the logic to parse JSONs and insert datasets                      |
| `form.html`          | `ckanext/datasetimporter/templates/datasetimporter/form.html`                | Frontend template for the dataset import form                              |
| `status.html`        | `ckanext/datasetimporter/templates/datasetimporter/status.html`              | Template for real-time task progress tracking                              |
| `form_logic.js`      | `ckanext/datasetimporter/public/js/form_logic.js`                            | JavaScript file to handle form submission and feedback                     |
| `add_dataset.html`   | `ckanext/gitimport/templates/snippets/add_dataset.html`                      | Overwrite this to add a custom “Dataset Importer” button for admins        |

## 4. Functional Specifications

- **Features:**

| **Feature**                      | **Description**                                                                 | **Technical Implementation**                                                                                         |
|----------------------------------|---------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|
| **Bulk Dataset Import**         | Allows uploading multiple datasets as JSON files within a ZIP archive.         | Uploaded ZIP is extracted and processed via a background thread using Python’s `os`, `zipfile`, and `psycopg2`. Each file is parsed and inserted into the CKAN database. |
| **User-Friendly Form**          | A structured web form guides the user step-by-step.                            | Implemented in `form.html` using Bootstrap. Rendered via Flask Blueprint in `views.py`.                             |
| **Prefix-Based Dataset Naming** | Automatically prepends a user-defined prefix to each dataset name for uniqueness. | Done in `insert.py` using `slugify` function on the prefix + id.                                                   |
| **Organization Assignment**     | All uploaded datasets are assigned to a selected CKAN organization.            | Organization ID is passed to the DB insert logic as `owner_org`.                                                    |
| **Repository Name Tagging**     | Adds the user-defined repository name as a dataset extra.                      | Inserted in the `package_extra` table during dataset creation.                                                      |
| **Progress Tracking via Status Page** | After submission, a unique URL shows the progress of the import.          | A `task_status` dictionary tracks messages using a unique `task_id`. Status is queried via a `/status` endpoint.    |
| **Admin-only access**           | Only system administrators can access and use the plugin.                      | Checked using CKAN’s `check_access('sysadmin', ...)` method in `views.py`. Unauthorized users receive a 403 page.   |

### • User Roles:

| **Role**                 | **Access Level** | **Permissions**                                                                 |
|--------------------------|------------------|----------------------------------------------------------------------------------|
| **Sysadmin**             | Full access      | - View and use the importer form  <br> - Submit datasets <br> - Monitor status <br> - View success/errors |
| **Editor / Member / Visitor** | No access        | - Cannot see or interact with the importer  <br> - Will receive a 403 error if URL is accessed manually |


## 5. Data Handling

### • Input/Output:

The plugin is designed to process dataset metadata in **JSON format**.  
Users upload a **ZIP archive** containing one or more `.json` files, each conforming to a structure expected by the CKAN database schema. These files typically contain fields such as:

- Title  
- Description  
- Creator  
- Publisher  
- Distributions  

Upon successful import, the plugin creates:

- **CKAN Datasets** (`package` entries) for each JSON file.  
- **CKAN Resources** (`resource` entries) for each distribution defined within a dataset.  
- **Metadata Extensions** (`package_extra` entries) to store additional fields like language, location, and repository name.

> No files are permanently stored on disk; they are **extracted temporarily, processed, and cleaned up during execution**.

---

### • Data Flow:

1. **User Submission:**  
   The user uploads a ZIP file and submits the form with the required metadata (organization, prefix, repository name).

2. **Temporary Storage:**  
   The uploaded ZIP is saved in `/srv/app/tmp/` and extracted into a temporary folder.

3. **Parsing & Insertion:**  
   A background Python thread walks through the extracted directory, reading each JSON file and parsing its contents.

4. **Database Insertion:**  
   Each valid JSON file is converted into a dataset in the CKAN PostgreSQL database.  
   Datasets and their resources are inserted using raw SQL via `psycopg2`.

5. **Error Handling:**  
   If a file is invalid or already exists, it is skipped and logged to:  
   `/srv/app/LOG/views_log.txt`

6. **Reindexing:**  
   After all datasets are processed, CKAN’s search index is rebuilt to reflect the new entries using:
   ```bash
   ckan -c /root/ckan/etc/default/ckan.ini search-index rebuild -o

7. **Status Tracking:**  
   Throughout the process, the plugin updates a status message mapped to a unique `task_id`.  
   Users can monitor the import progress by visiting:

## 6. Security Considerations

### • Authentication:

The `datasetimporter` plugin leverages **CKAN’s built-in authentication system** to manage access:

- **Sysadmin Restriction:**  
  Only users with `sysadmin` privileges can access the `DatasetImporter` interface and functionality.  
  This is enforced in `views.py`.  
  Unauthorized users attempting to access the plugin’s routes are redirected to a **403 error** page with a helpful message.

- **Session-Based Access:**  
  The current user is obtained from the CKAN session (`toolkit.c.user`) and validated against their permissions.

---

### • Data Protection:

- **Temporary File Handling:**
  - Uploaded ZIP files and extracted JSONs are saved temporarily in `/srv/app/tmp/` for processing.
  - These files are **not stored permanently** and are **automatically cleaned up** after execution.

- **Input Sanitization:**
  - Filenames are sanitized using `secure_filename` from `werkzeug` to prevent directory traversal or code injection vulnerabilities.

- **Database Transactions:**
  - All inserts to the PostgreSQL database are **wrapped in transactions**.
  - If any step fails, a rollback ensures the database remains consistent.

- **Logging & Error Visibility:**
  - Processing errors are logged to a dedicated file (`LOG/views_log.txt`) without exposing sensitive information to the user interface.

- **No External Network Calls:**
  - The plugin **does not expose APIs** or send data to external services, minimizing attack surfaces.

## 7. Performance Metrics

### • Benchmarks:

Several tests were conducted using two distinct insertion strategies:

- **Tests 1–7**: Used the **CKAN API** for dataset creation  
- **Tests 9–12**: Used direct **PostgreSQL insertion** with `psycopg2`

The results showed clear differences in performance:

| **Test** | **Method**              | **Datasets**  | **Insertion Time**          | **Reindexing Time**             | **CKAN UI Impact**                        |
|----------|-------------------------|---------------|------------------------------|----------------------------------|--------------------------------------------|
| 5        | CKAN API (Async, 5 threads)   | 1,000         | ~40 min                      | Not measured                     | UI slightly degraded                       |
| 6        | CKAN API (Async, 50 threads)  | 1,000         | <20 min                      | Not measured                     | UI sluggish                                |
| 7        | CKAN API (Async, 50 threads)  | 129,951       | ~3 hours (8,577 inserted)    | Ongoing                          | Homepage performance poor                  |
| 9        | psycopg2 script              | 10            | Instant                      | 4 min                            | CKAN unavailable during indexing           |
| 10       | psycopg2 script              | 1,000         | Instant                      | 4 min                            | CKAN unavailable during indexing           |
| 11       | psycopg2 script              | 2,000         | Instant                      | 1 min (partial update)           | CKAN fully available                       |
| 12       | psycopg2 script              | ~130,000      | ~4 min                       | ~50 min                          | CKAN fully available                       |

---

### • Optimization:

- **Direct PostgreSQL insertion** (`psycopg2`) significantly outperformed the CKAN API in both speed and reliability.

- **Indexing** remains the primary bottleneck, especially for large datasets (e.g., 130k records).

- Disabling **non-essential CKAN extensions** (e.g., SPARQL plugins) improved indexing performance.

- **Thread concurrency** helped with CKAN API imports but required careful tuning to avoid UI slowdowns.


## 8. Assumptions

### • Preconditions:

These are the conditions expected to be true before using the `DatasetImporter` plugin:

- The CKAN instance is properly installed and running.
- The user accessing the plugin has admin (`sysadmin`) privileges.
- The user has prepared a `.zip` file containing one or more valid JSON metadata files.
- Each JSON file must conform to the expected schema with:
  - A root result field
  - A valid dataset ID
- The required PostgreSQL tables (`package`, `resource`, and `package_extra`) exist and are compatible with **CKAN 2.9+**.
- A working connection to the CKAN database and search indexing system (e.g., Solr) is established.
- The folder `/srv/app/tmp/` is writable by the CKAN process for temporary file storage.

---

### • Post-conditions:

These are the outcomes guaranteed after a successful plugin execution:

- All valid JSON files in the ZIP archive are **parsed and imported** into the CKAN database.
- Each new dataset receives a **unique name** composed of a user-defined prefix and dataset ID.
- Datasets are **assigned to the selected organization** and **tagged** with the provided repository name.
- A **progress page** is available at a unique URL for tracking the import status.
- After insertion, a **CKAN reindexing process is triggered** to reflect the new datasets in the UI.


## 9. Plugin Architecture

- **Input and Output + Components and connections between them**

<img src="https://github.com/user-attachments/assets/61592ffd-ddb6-4cd7-94b3-87f496c51ea5">

## 10. Maintenance and Support

### • Events requiring updates:

- **New Input Format:**  
  Support is currently limited to JSON files structured in a specific schema.  
  If a new metadata schema or format (e.g., XML, YAML) is introduced, the plugin must be extended to parse and validate it.

- **Change in CKAN Version/API:**  
  If CKAN introduces breaking changes in its database schema, plugin API, or reindexing commands, compatibility updates will be necessary.

- **Security Patches:**  
  Any newly discovered vulnerabilities in the plugin logic (e.g., file upload handling or background processing) must trigger immediate maintenance.

- **Violation of Pre-conditions:**
  - Uploading non-ZIP formats.  
  - Submitting malformed JSONs.  
  - Unauthorized access attempts from non-admin users.

- **Functional Requests:**
  - Support for multilingual titles or richer metadata.  
  - Adding dataset previews or statistics on import results.

---

### • Update Procedures:

- **Codebase Update:**
  - Pull the latest version from the GitHub repository:
    ```bash
    git pull origin main
    ```
  - Reinstall the plugin:
    ```bash
    pip install -e .
    ```
  - Restart CKAN:
    ```bash
    docker compose restart ckan
    ```

- **Schema Change Update:**
  - Modify `insert.py` to accommodate new JSON structures.

- **Form Input Change:**
  - Update `form.html` and `form_logic.js` if the form inputs change.

- **Template Update:**
  - If the interface needs enhancements, update the templates in `templates/datasetimporter/`

---

### • Support Channels:

- **Maintainer**: Samer Sakor  
- **Affiliation**: TIB - SDM  
- **Email**: [samer.sakor@tib.eu](mailto:samer.sakor@tib.eu)  
- **GitHub issues**: [github.com/SDM-TIB/ckanext-datasetimporter/issues](https://github.com/SDM-TIB/ckanext-datasetimporter/issues)  
- **Documentation**: `README.md` in plugin root directory

