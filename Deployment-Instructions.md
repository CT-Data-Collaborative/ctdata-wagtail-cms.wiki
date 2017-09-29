# Deploying Wagtail CMS

The CTData CMS is deployed to an AWS ec2 server that is built using docker-machine and deployed to using docker-compose.

The build and deploy process takes place on a separate ec2 instance that is set up just for application deployment purposes. This ensures that docker-machine credentials aren't tied to one computer and allows multiple staff to initiate the deployment process.

Launching a new CMS instance should only need to be done if there is some sort of corruption of the existing server. It should be done using a recent backup in order to preserve content.

### Building from a backup

1. SSH into admin server using the provided .pem file
2. `cd projects/cms` (create if necessary)
3. Get the latest application code via `git pull`. You'll need to enter the provided id_rsa password.
4. Copy `.env` and `service_credentials.json` files from private git repo into application directory (~/projects/cms/ctdata-wagtail-cms).
5. Create backup directory at `~/projects/cms/ctdata-wagtail-cms-backups`, cd into it, and `aws s3 sync s3://ctdata-wagtail-cms-backups ./` to pull down backup files
6. Create and activate docker-machine:
     `docker-machine create --driver amazonec2 --amazonec2-region us-east-1 --amazonec2-zone a --amazonec2-instance-type t2.small --amazonec2-root-size 32 --amazonec2-security-group launch-wizard-1 MACHINE-INSTANCE`
7. docker-compose up -d postgres
8. docker cp ./path-to-backups/BACKUP_FILE POSTGRES_CONTAINER_ID:/backups/BACKUP_FILE
9. docker-compose run postgres restore BACKUP_FILE
10. docker-compose run django python manage.py migrate
11. docker-compose up -d
12. Confirm that server came up correctly
13. Toggle GoDaddy DNS settings
