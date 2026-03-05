It is always recommended to keep your Prologue instance up to date with each new release. As the project is under very active development, updates are frequent. If you have customized Prologue, you may want to review updates carefully to see what has changed.

If update checks are enabled in the admin config, when an admin user logs in, Prologue reaches out to GitHub to see if a newer release is available. If so, the admin will receive a notification. No information about your instance is sent to GitHub - Prologue simply fetches the latest release version number and compares it to the existing one in its version.php file to determine if there is a new update.

In version 0.0.5, we implemented an update system that makes it very easy and safe to upgrade your Prologue instance.

## Step 1

### Web Hosting & Servers

Simply upload the new files to the server, overwriting the old ones. Keep in mind that if you're running Prologue on a web hosting account or web server, you typically only need to update the contents of the public_html folder. For most updates, you shouldn't need to upload the storage folder as by default it contains thousands of emoji files which may be time consuming to upload and do not change between releases.

### Docker

There are various ways to update your Docker container. More details to come later, but the workflow is basically the same as any other Docker container.

## Step 2

Once you've updated the files, the next step is to upgrade your database. First, navigate to your install. You should see an update required message. Depending on a variety of factors, you may see a button that prompts you to go to the update page. If you do not see that button, just go to /update in your browser's address bar.

To prevent conflicts from more than one person tries to run the database migration at the same time, initiating an update locks the updater for two minutes. If there is a problem with the update process, you can troubleshoot the issue and try again after the two minutes is up.

It's generally OK to skip versions - the updater automatically runs incremental database migrations sequentially. Note: if you are running a build of Prologue earlier than 0.0.3, this will not work, and you will have to make the database changes manually.

We've also incorporated a front end check that compares the version of the page that was loaded to the server's current version. If you update your Prologue instance while you or a user have it open, all requests to the backend will be blocked from that page, and an overlay will display a message that the page needs to be refreshed to continue using the application.