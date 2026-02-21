```markdown
# Self-Hosting Prologue on a Web Server

**Note:** There are two main ways to host Prologue. My personal favorite (and the easiest for most people) is running it on a traditional web server. This makes it simple for the people you care about to find and use — just share the URL. Prologue works with almost any standard shared hosting account or VPS. If you'd like to run it in Docker, please refer to [this article](https://github.com/michaelstaake/Prologue/wiki/Quick-Start-Guide-(Docker))

If you haven’t picked a hosting provider yet, I’d love it if you chose one of the hosts listed on the [Prologue website](https://prologue.chat/) — it directly supports the project. That said, feel free to use whatever you already have or the cheapest option that meets the requirements. No judgment here!

### Server Requirements
Your hosting account or web server must support:

- **PHP** 8.4 or 8.5 (common extensions including mbstring are required)
- **Apache** (or any compatible web server that supports `.htaccess` files)
- **MySQL** (or a compatible database server)
- **SMTP** access (required for account validation, two-factor authentication, and password resets)
- **SSL/TLS** (HTTPS) enabled on your domain

---

### How to Get Started

1. **Download Prologue**  
   Grab the latest release from [GitHub Releases](https://github.com/michaelstaake/Prologue/releases).

2. **Upload the Files**  
   Use FTP, cPanel File Manager, or your host’s interface to upload everything.

   - **Web root** (usually called `public_html`): Upload the *contents* of the `public_html` folder into your web root directory.  
   - **Storage folder**: Upload the entire `storage` folder **outside** the web root (this holds error logs, user avatars, and chat attachments — security matters!).  
   - **Database schema**: Upload `database.sql` **outside** the web root (the installer needs it).  

   **Do NOT** upload `docker-compose.yml` or `Dockerfile` unless you’re using Docker.

3. **Create the Database**  
   In your hosting panel, create a new MySQL database and a database user with **full privileges**. Make a note of these four items (you’ll need them in the next step):
   - Database host (usually `localhost`)
   - Database name
   - Database username
   - Database password

4. **Create the Email Account**  
   Most hosts include SMTP, or you can use any standard SMTP provider (MXroute, etc.).  
   Note these details:
   - SMTP host
   - SMTP username
   - SMTP password

   **Pro tip:** Set up proper DNS records (SPF, DKIM, DMARC) for your domain to avoid spam filters. On cPanel, check **Email Deliverability**. Skipping this often lands Prologue's emails in spam or blocks them entirely.

5. **Configure the Application**  
   - Find `public_html/app/config/example.config.php`  
   - Rename it to `config.php` (remove “example.”)  
   - Open it in any text editor (or use cPanel’s built-in editor)

   Update the top section with your details:

   ```php
   define('CONFIG_DB_HOST', 'localhost');           // Your database host
   define('CONFIG_DB_USER', 'your_db_user');        // Database username
   define('CONFIG_DB_PASS', 'your_db_password');    // Database password
   define('CONFIG_DB_NAME', 'your_db_name');        // Database name

   define('CONFIG_APP_URL', 'https://chat.example.com');   // Full URL, no trailing slash
   define('CONFIG_APP_BASE_PATH', '');                     // Leave blank unless using a subfolder
   ```

   Also set these three paths (the example values usually work on cPanel — just change the username part):

   ```php
   define('CONFIG_STORAGE_FILESYSTEM_ROOT', '/home/yourusername/storage');
   define('CONFIG_ERROR_LOG_FILE', '/home/yourusername/storage/error.log');
   define('CONFIG_DATABASE_SCHEMA_FILE', '/home/yourusername/database.sql');
   ```

6. **Visit Your Site**  
   Open your browser and go to your Prologue URL (e.g. `https://chat.example.com`).  
   You should see the login page.  
   **404 error?** Make sure the `.htaccess` file was uploaded to the web root.

7. **Run the Installer**  
   Go to `/install` (example: `https://chat.example.com/install`).  
   Enter your desired **admin** username, password, and email, then click **Install**.

   **Troubleshooting:**
   - Login page displays properly but installer shows 404 → Database is not empty (drop all tables first).
   - “Could not read database schema file” after clicking Install → Check the `CONFIG_DATABASE_SCHEMA_FILE` path or file permissions.

   When successful, you’ll be redirected to the login page with a “Installation complete!” message. Log in with the admin account you just created.

8. **Configure Email (Critical!)**  
   The very first admin login skips two factor authentication, but **future logins will require it**. Set up email immediately or you may lock yourself out. If this happens, you can use something like phpMyAdmin to modify the mail_ items in the settings table

   - Go to **/config** (or click **Settings** → **Admin** → **Config**)
   - Enter your SMTP details and click **Save**
   - AFTER saving, click the **Test Email** button

   You should receive a notfication that the test email was sent. Check your inbox - **if you don't see anything, check the spam folder**.  
   If you get an error, double-check your SMTP credentials and DNS settings.

9. **Invite Your People**  
   By default, new users need an invite code. As you're the only user right now, you'll need to generate some invite codes.

   - Go to **Settings** → scroll to **Invites**  
   - Generate and share codes with friends, family, roommates, coworkers, etc.

   To change invite rules (enable/disable invites, how many invite codes each user can create):  
   **Settings** → **Admin** → **Config**

---

### Enjoy Prologue!

I really hope you love it. If you run into any issues, have feedback, or just want to say hi, head over to:
- [GitHub Discussions](https://github.com/michaelstaake/Prologue/discussions)
- [GitHub Issues](https://github.com/michaelstaake/Prologue/issues)

Happy chatting!  
— Michael
```