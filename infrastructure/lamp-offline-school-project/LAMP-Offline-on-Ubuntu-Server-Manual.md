# LAMP Offline on Ubuntu Server Manual

## Overview

This manual documents how a LAMP stack (Linux, Apache2, MySQL, PHP) plus phpMyAdmin was installed on an Ubuntu Server 22.04 machine with **no Internet access**. Every `.deb` package was downloaded on another machine, copied to a USB drive, and installed on the server with `dpkg -i`. The same project then covers replacing the default web page, creating a small database, and creating users, groups and file permissions.

It began as a group school project (class TGEIO22, Escola Profissional Val do Rio) done while learning Ubuntu and Linux. The credentials in the source repository are lab values used in class and are deliberately left out of this manual.

The full project lives in its own repository: [A-DW/lamp-offline-school-project](https://github.com/A-DW/lamp-offline-school-project). This file is the structured learning summary and quick reference.

---

## Layout and components

```text
USB drive (every .deb, downloaded elsewhere)
   |
   v   mount at /mnt/usb, install with dpkg -i
Ubuntu Server 22.04 (no Internet)
   Apache2 2.4.52  ->  PHP 8.1.2 (libapache2-mod-php8.1)  ->  MySQL 8.3.0
                                        |
                                phpMyAdmin 5.1.1 (/phpmyadmin)
```

| Piece | Detail |
|-------|--------|
| Hardware | Intel Core 2 Duo 2.66 GHz, 1 TB storage |
| OS | Ubuntu Server 22.04 (jammy, amd64), started from a Ventoy USB drive |
| Apache2 | 2.4.52-1ubuntu4.9, packages listed in install order in `packages/apache.txt` |
| MySQL | 8.3.0 Community Server bundle (`.deb-bundle.tar`), order in `packages/mysql.txt` |
| PHP | 8.1.2 (`php8.1`), full list in `packages/php.txt` |
| phpMyAdmin | 5.1.1, 49 packages in `packages/phpmyadmin.txt` |
| Package source | [ubuntu.pkgs.org](https://ubuntu.pkgs.org) and the MySQL Community Server archive |

---

## Why this approach was chosen

The server had no Internet access, so `apt install` was not available. Downloading every `.deb` on another machine and installing from a USB drive works in that situation and teaches how packages and their dependencies fit together.

Trade-offs: the dependencies must be worked out by hand, packages must match Ubuntu 22.04 (jammy) and amd64, and the installation order matters. MySQL is installed one package at a time so the machine is not overloaded. Nothing here is updated automatically.

---

## Exact procedure

### 1. Install Ubuntu Server

1. The disk had to be wiped first. E2B with a Windows 10 installer was used only to format the disk; Windows itself was never installed.
2. Ubuntu Server 22.04 was started from a USB drive created with Ventoy and the Ubuntu Server ISO.
3. During setup the server IP was configured and SSH was installed (SSH ended up not being used).

### 2. Mount the USB drive

```bash
lsblk
sudo mkdir /mnt/usb
sudo mount /dev/<device-name> /mnt/usb    # e.g. /dev/sdb1
cd /mnt/usb
ls
```

To eject safely, leave the directory first:

```bash
cd ~
sudo umount /mnt/usb
```

### 3. Install Apache2

Install the packages from `packages/apache.txt` one by one, in the listed order, then run the final wildcard install to catch missing dependencies:

```bash
cd /mnt/usb/<apache-folder>
sudo dpkg -i <package>.deb
sudo dpkg -i apache2*.deb
sudo systemctl status apache2
```

Set the server name and allow Apache through the firewall:

```bash
sudo nano /etc/apache2/apache2.conf     # add at the end: ServerName <server-IP>
sudo ufw allow in "Apache Full"
```

Browsing to the server IP should show the default Apache page.

### 4. Install MySQL Server

Copy `mysql-server_8.3.0-1ubuntu22.04_amd64.deb-bundle.tar` to the drive, mount it and extract it:

```bash
sudo tar -xvf mysql-server_8.3.0-1ubuntu22.04_amd64.deb-bundle.tar
ls
```

Install the packages **one at a time**, in the order of `packages/mysql.txt`:

```bash
sudo dpkg -i <package>.deb
```

- Packages marked `(ubuntu.pkgs.org)` in the list are not in the bundle and must be downloaded separately.
- At `mysql-community-server`, set the root password and choose **RECOMMENDED**.
- At `mysql-server`, set the root password again and choose **RECOMMENDED**.

Test the server:

```bash
sudo systemctl status mysql      # should be active (running)
sudo mysql -u root -p
```

At the `mysql>` prompt the project creates a test user with all privileges (the user name and password are lab placeholders here):

```sql
CREATE USER '<user>'@'localhost' IDENTIFIED BY '<password>';
GRANT ALL PRIVILEGES ON *.* TO '<user>'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

Leave the client with `EXIT;` or `Ctrl+D`. `Ctrl+Z` only suspends the process.

### 5. Install PHP and connect it to Apache

Put all PHP `.deb` files from `packages/php.txt` in one folder on the drive and install them together:

```bash
cd /mnt/usb/<php-folder>
sudo dpkg -i *.deb
php -v      # should report PHP 8.1.x
```

In `/etc/apache2/mods-enabled/dir.conf`, `index.php` must come **before** `index.html` in `DirectoryIndex`; by default they are the other way around:

```apache
DirectoryIndex index.php index.html index.cgi index.pl index.xhtml index.htm
```

```bash
sudo systemctl restart apache2
sudo systemctl status apache2
sudo nano /var/www/html/index.php
```

Test file content:

```php
<?php
phpinfo();
?>
```

Connect a network cable from the server to a network, then open `http://<server-IP>/index.php`. The PHP information page confirms PHP is configured. If another desktop on the same network cannot reach the server because of network restrictions, test from an unrestricted machine.

### 6. Install phpMyAdmin

Place the 49 packages from `packages/phpmyadmin.txt` in a folder on the drive and install them together:

```bash
cd /mnt/usb/<phpmyadmin-folder>
sudo dpkg -i *.deb
```

- When asked to configure the database with `dbconfig-common`, select **No**.
- When asked for the web server, select **apache2**.

Below `# Global configuration` in `/etc/apache2/apache2.conf`, add the include, then restart Apache:

```apache
Include /etc/phpmyadmin/apache.conf
```

```bash
sudo systemctl restart apache2
sudo systemctl status apache2
```

Open `http://<server-IP>/phpmyadmin/index.php`.

### 7. Change the default web page

Copy the website to the USB drive, plug it in and mount it. Back up configuration files before changing them:

```bash
sudo cp /path/to/file.conf /path/to/file-backup.conf
```

Give `/var/www/html/` (owned by root) to `www-data` and make it readable:

```bash
sudo chown -R www-data:www-data /var/www/html/
sudo chmod -R 755 /var/www/html/
```

Edit `dir.conf` so your page comes first in `DirectoryIndex` (for an `index.html` page, put it before `index.php`), then create a site configuration:

```bash
sudo nano /etc/apache2/mods-enabled/dir.conf
sudo nano /etc/apache2/sites-available/mywebsite.conf
```

```apache
<VirtualHost *:80>
    ServerName yourdomain.com
    ServerAlias www.yourdomain.com
    DocumentRoot /var/www/yourdomain.com
    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

Create the document root, move the page in, enable the new site, disable the default one and restart:

```bash
sudo mkdir /var/www/yourdomain.com
sudo mv /path/to/your/html-file.html /var/www/yourdomain.com/
sudo a2ensite mywebsite.conf
sudo a2dissite 000-default.conf
sudo systemctl restart apache2
sudo systemctl status apache2
```

Opening the server IP should now show the new page.

### 8. Create a database

```bash
sudo mysql -u root -p
```

```sql
CREATE DATABASE <database>;
USE <database>;
CREATE TABLE <table> (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(50),
    turma VARCHAR(20),
    numero VARCHAR(10)
);
INSERT INTO <table> (nome, turma, numero) VALUES ('<name>', '<class>', '<number>');
SELECT * FROM <table>;
```

The project inserted one row per group member; personal data is not reproduced here. The `SELECT` showing the rows confirms the database works.

### 9. Users, groups and permissions

The project creates users with home directories, sets their passwords, creates two groups, adds members, and then sets ownership and mode on test files:

```bash
sudo useradd -m <user>             # repeated for each user
sudo passwd <user>
sudo tail /etc/passwd

sudo groupadd <group>
sudo usermod -aG <group> <user>
sudo tail /etc/group

sudo chown <user>:<group> <file>
sudo chmod 770 <file>
ls -l <directory>
```

Mode `770` gives the owner and the group read, write and execute, and gives everyone else nothing. In the project, two users' home directories were moved under a coordinator user's directory (`/home/Coordenador/mat` and `/home/Coordenador/pt`), each holding a test file owned by that user and the `Alunos` group.

---

## Common mistakes to avoid

| Mistake | Why it breaks things |
|---------|----------------------|
| Installing packages out of order, or for the wrong release | Dependencies fail; packages must match Ubuntu 22.04 (jammy), amd64, and follow the list order |
| Installing all MySQL packages at once | The source installs them one at a time so the machine is not overloaded |
| Leaving `index.html` before `index.php` in `DirectoryIndex` | The default order shows `index.html` first, so the PHP page is not served as the index |
| Writing `<? php.info(); ?>` | The stray dot and space are wrong; the function is `phpinfo();` and `php` must follow `<?` directly |
| Browsing to `/info.php` when the file is `index.php` | The URL must match the file you created |
| Pressing `Ctrl+Z` in the MySQL client | It only suspends the process; leave with `EXIT;` or `Ctrl+D` |
| Changing configuration without a backup | The source copies each file to a `-backup` name before editing |

---

## Troubleshooting

| Symptom | Likely cause | What to check or fix |
|---------|--------------|----------------------|
| Default Apache page still shows after the PHP or site change | `DirectoryIndex` order, or the default site still enabled | `dir.conf` order, `a2ensite`/`a2dissite`, restart Apache |
| PHP page does not appear | Syntax error in the test file, or wrong file name in the URL | `<?php phpinfo(); ?>` spelling and the file name |
| Server unreachable from another desktop | Network restrictions on that network | Test from an unrestricted machine |
| Missing dependency during `dpkg -i` | A package is missing or installed too early | Follow the list order, then run the final wildcard install |
| MySQL does not respond | Service not running | `sudo systemctl status mysql` |
| Web files not readable | Ownership or mode on `/var/www/html/` | `chown -R www-data:www-data` and `chmod -R 755` |

---

## Observations (not stated in the source docs)

These come from reading the files in the source repository:

- The MySQL test user is granted all privileges on all databases (`ON *.*`). That suits a lab, not a production server.
- `packages/mysql.txt` includes the bundle's test and debug packages (`mysql-community-test`, `mysql-community-test-debug`, `mysql-community-server-debug`, `mysql-testsuite`), and `packages/php.txt` also lists base-system and build packages such as `libc6`, `dpkg`, `coreutils` and `gcc-11`, plus `php8.1-fpm`, `php8.1-cgi` and `php8.1-dev`. The source does not say why they were needed.
- The source repository has no license file.

---

## Final working state

```text
Server:       Ubuntu Server 22.04, no Internet, packages installed from USB with dpkg -i
Apache2:      2.4.52, ServerName set, UFW "Apache Full" allowed, custom site via a2ensite
PHP:          8.1.2, index.php first in DirectoryIndex, phpinfo() test page
MySQL:        8.3.0, root and test user, sample database created
phpMyAdmin:   5.1.1 at /phpmyadmin (Include /etc/phpmyadmin/apache.conf)
Users:        test users, two groups, mode 770 test files
```

Full project and documentation: [A-DW/lamp-offline-school-project](https://github.com/A-DW/lamp-offline-school-project)
