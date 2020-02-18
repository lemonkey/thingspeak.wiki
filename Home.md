Welcome to the thingspeak wiki!

# 20200218

## Database Recovery

To backup:
mysqldump --all-databases --single-transaction --quick --lock-tables=false > full-backup-$(date +%F).sql -u root -p

To restore:
mysql -u root -p < backup_file.sql