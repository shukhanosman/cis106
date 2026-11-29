# Deliverable 2 – Setting Up the Web Server

## 1. Server Hardware Specifications (Virtual Machine Settings)

The Debian Web Server virtual machine was created using Oracle VirtualBox. The virtual machine settings are shown in the screenshot below.

![img](webserver_properites.png)



## 2. Debian Login Screen

The screenshot below shows the Debian server console after logging in to the server.
![img](debian_login_screen.png)


## 3. IP Address of the Debian Server Virtual Machine

To find the IP address of my Debian Server virtual machine, I used the following command: `ip -br addr`

![img](ip_address.png)

## 4. Work with Firewall in Debian

## FIREWALL

  - A firewall helps protect a computer by controlling incoming and outgoing network traffic.
  - In Debian, UFW (Uncomplicated Firewall) is used to manage firewall rules.

- **How do you check if the Firewall is running?**
  - **Command:**
    - `sudo ufw status`
  - This command checks the status of the UFW firewall. It tells me whether the firewall is active or inactive and displays the firewall rules if it is active.
  - If the firewall is running, the output will show:
    - `Status: active`
  - If the firewall is not running, the output will show:
    - `Status: inactive`

- **How do you disable the Firewall?**
  - **Command:**
    - `sudo ufw disable`
  - This command disables the UFW firewall. When the firewall is disabled, it will no longer enforce its configured firewall rules.

- **How do you add Apache to the Firewall?**
  - **Command:**
    - `sudo ufw allow 'Apache'`
  - This command allows Apache web server traffic through the firewall using the Apache firewall profile.

  - If the Apache profile is not available, I can use:
    - `sudo ufw allow 80/tcp`
  - This command allows incoming HTTP traffic through TCP port 80, which is the default port used by Apache for regular web traffic.

- **Examples**
  - Check the firewall status:
    - `sudo ufw status`
  - Disable the firewall:
    - `sudo ufw disable`
  - Allow Apache through the firewall:
    - `sudo ufw allow 'Apache'`
  - Allow HTTP traffic through port 80:
    - `sudo ufw allow 80/tcp`


## 5. Working with Apache Commands

### 1. How do you check if Apache is running?

- **Command:**
  - `sudo systemctl status apache2`

- This command checks the current status of the Apache web server. It tells me whether Apache is running, stopped, or has an error. If Apache is running properly, the status will show **active (running)**.

![img](apache_staus.png)

### 2. How do you stop Apache?

- **Command:**
  - `sudo systemctl stop apache2`

- This command stops the Apache web server. After running this command, the web server will no longer serve webpages until it is started again.

![img](stop_apache.png)

### 3. How do you restart Apache?

- **Command:**
  - `sudo systemctl restart apache2`

- This command restarts the Apache web server. It stops Apache and starts it again. This is useful after making changes to Apache configuration files.

![img](apache_restart.png)

### 4. What is the command used to test Apache configuration?

- **Command:**
  - `sudo apache2ctl configtest`

- This command checks Apache configuration files for syntax errors. If the configuration is correct, it will display **Syntax OK**. It helps me make sure there are no configuration errors before restarting Apache.

![img](apache_configuration.png)

### 5. What is the command used to check the installed version of Apache?

- **Command:**
  - `sudo apache2 -v`

- This command displays the installed Apache version and the build information. It helps me identify which version of Apache is installed on my Debian server.

![img](apache_version.png)

### 6. What are some common configuration files for Apache?

- **Common Apache configuration files and directories:**

  - `/etc/apache2/apache2.conf`
    - This is the main Apache configuration file. It contains the main settings for the Apache web server.

  - `/etc/apache2/ports.conf`
    - This file defines the ports Apache listens on, such as port 80 for HTTP.

  - `/etc/apache2/sites-available/`
    - This directory contains configuration files for websites that can be enabled on Apache.

  - `/etc/apache2/sites-enabled/`
    - This directory contains the website configurations that are currently enabled.

  - `/etc/apache2/mods-available/`
    - This directory contains available Apache modules.

  - `/etc/apache2/mods-enabled/`
    - This directory contains the Apache modules that are currently enabled.

- **Command to list the Apache configuration files:**
  - `ls /etc/apache2`

![img](apache_config_files.png)


### 7. Where does Apache store logs?

- Apache stores its log files in the following directory:

  - `/var/log/apache2/`

- Apache uses log files to record information about website requests, errors, and server activity.

- **Common log files:**

  - `access.log`
    - Records requests made to the web server, such as visitors accessing webpages.

  - `error.log`
    - Records errors and problems that occur while Apache is running.

- **Command to list the Apache log files:**
  - `ls /var/log/apache2`

![img](list_apache_logfiles.png)


### 8. What are some basic commands we can use to review logs?

- **Commands:**

  - `sudo tail /var/log/apache2/access.log`
    - Displays the last 10 lines of the Apache access log.

  - `sudo tail -n 8 /var/log/apache2/access.log`
    - Displays the last 8 lines of the access log.

  - `sudo tail -f /var/log/apache2/access.log`
    - Continuously displays new entries added to the access log in real time.

  - `sudo tail /var/log/apache2/error.log`
    - Displays the last 10 lines of the Apache error log.

  - `sudo less /var/log/apache2/error.log`
    - Opens the error log so I can scroll through and review the log entries.

![img](recent_log_8.png)