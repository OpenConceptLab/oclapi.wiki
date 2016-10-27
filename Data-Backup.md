A cron job has been setup to take backup which will run at midnight every Sunday.

You can list the cronjobs in staging/production, by:
* ssh to the box
* crontab -l -- list jobs
* crontab -e -- Edit job (with great power comes great responsibility!) 
 
Taking manual backups using the backup script is also straightforward - run the following command:
oclapi/django-nonrel/ocl/deploy/mongo_backup.sh

Backups are timestamped tar files stored in ~/backups.

To restore the database using the restore script - run the following command in oclapi :
* ssh to the box
* ~/oclapi/django-nonrel/ocl/deploy/mongo_restore <backup_file_location>

