This page explains how to backup the SFTPGo Configuration Database.

You can back up the SFTPGo configuration database by exporting it via the **dumpdata** REST API and saving the JSON file, then restoring it later with _initprovider --loaddata-from_.

# Export the configuration database

Log in to the SFTPGo WebAdmin interface at http://<host>:8080/web/admin.

## Go to the Maintenance section.

Use the dumpdata REST API (or the “Export” option in the Maintenance UI) to generate a JSON dump of the configuration database.
This file contains all users, folders, and settings.

Save the JSON file to a secure location, e.g.:

`````
curl -u admin:password \
  -H "Content-Type: application/json" \
  -d @/path/to/dumpdata.json \
  http://<host>:8080/api/v1/maintenance/dumpdata
`````

or simply download it from the WebAdmin UI.

## Store the backup

Keep the JSON file in a safe, versioned location (e.g., a backup server, Git repository, or encrypted storage).

Optionally, compress it:

`````
gzip -c /path/to/dumpdata.json > /path/to/dumpdata.json.gz
`````

## Restore the configuration database

When you need to restore:

Ensure SFTPGo is running (or stopped, depending on your workflow).

Run:

`````
sftpgo initprovider --loaddata-from /path/to/dumpdata.json
`````

This will:

* Create/update the database schema.
* Load the configuration from the JSON file.

If you want to remove the backup file after restoration, add:

`````
sftpgo initprovider --loaddata-from /path/to/dumpdata.json --loaddata-clean
`````