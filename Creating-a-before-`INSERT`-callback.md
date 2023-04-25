Developers sometimes have a use-case where they wish to upload only *certain* records to their HTTP server.  Since the plugin's HTTP service operates by consuming records found in its SQLite database, one must implement logic before the plugin performs the database `INSERT`.

