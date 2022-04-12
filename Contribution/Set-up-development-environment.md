# Set up development environment in your computer.

## **Install pre-requisites**

First of all you need to setup some pre requisites in your device.

1. [git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) version control system.

2. If you are using an another operating system (not windows) you will need an necessary program to execute batch(.bat) scripts.

## Clone the plugin repository

1. Install an application (XAMPP, WampServer, etc...) that can execute the WordPress on your computer.

> In this documentation we use **XAMPP**

2. Start XAMPP

3. Go to the root folder.

> Most of the times it may C:\xampp\htdocs. 'www' in WampServer.

4. Now, open git bash and clone the repository,

```text
    git clone https://github.com/Himashana/Maintenance-Alerts-WP-Plugin.git
```

5. Next, go to the local repository ('Maintenance-Alerts-WP-Plugin) and make a folder exactly the name : wordpress. This is where you install the WordPress application.

> 'wordpress' folder is ignore by the git.

6. Install the WordPress in the folder 'wordpress'.

**The file structure in the XAMPP root folder must be like this,**

```text
Maintenance-Alerts-WP-Plugin/
├── [Plugin repository files]
├── wordpress/
│   ├── wp-admin/
│   ├── wp-content/
|   ├── wp-includes/
│   ├── ...
│   ├── ...
├── ...
├── ...  
```

**Now you have successfully set up the development environment.**

<hr>

**Next**<br>

> [Branches](https://github.com/Himashana/Maintenance-Alerts-WP-Plugin/wiki/Branches)