A cron job has been setup to take backup which will run at 12am every Sunday.

To see cron jobs in any environment, do the following steps :-
1) ssh into the particular environment ==> (ssh@IP_OF_ENV )
2) to list all the cron job on the environment ==> crontab -l 
3) to edit commands ==> crontab -e  
 
Taking manual backups using the backup script is also straightforward - run the following command:
./mongo_backup.sh

Backups are timestamped tar files stored in ~/backups.

To restore the database using the restore script - run the following command in oclapi :
./mongo_restore <backup_file_location>

Steps to take backup:
1) ssh into the environment (NOTE:- Your public keys should be added for this in the environment first)
2) cd oclapi/django-nonrel/ocl/deploy
3) ./mongo_restore <backup_file_location>

