# FAQs

- **Q: What type of data can I import with this plugin?**  
  - **A:** The plugin currently supports JSON metadata files that describe datasets in a CKAN-compatible structure.

- **Q: Do I need to compress the files before uploading?**  
  - **A:** Yes. The plugin expects a ZIP file containing one or more `.json` files.

- **Q: How do I track the import progress?**  
  - **A:** After submitting the form, a unique tracking link will appear. You can bookmark or copy this link to check the progress at any time.

- **Q: Who can use the DatasetImporter plugin?**  
  - **A:** Only admin (`sysadmin`) users can see the upload button and access the plugin. Unauthorized users will see a 403 error page.

- **Q: Where are logs saved?**  
  - **A:** All actions and errors are logged to a file at:  
    `ckanext/datasetimporter/LOG/views_log.txt`

- **Q: What happens if a dataset already exists?**  
  - **A:** The system checks for existing dataset names. If a duplicate is found, the import is skipped and noted in the logs.

- **Q: What if nothing appears to happen after submission?**  
  - **A:** Check if JavaScript is enabled in your browser, and ensure that the plugin’s `form_logic.js` is loaded correctly. Also verify that you are uploading a valid `.zip` file.

- **Q: How do I uninstall or disable the plugin?**  
  - **A:** Simply remove `datasetimporter` from the `ckan.plugins` entry in your CKAN `ini` configuration file and restart the CKAN service.

- **Q: Can I use this plugin on Windows?**  
  - **A:** While development can be done on Windows, the plugin is optimized and tested for Docker-based CKAN environments, typically Linux-based.
