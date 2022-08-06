Welcome to the Guide for those wishing to move from the now end of life QPKGs I used to create for the HDHomeRun DVR engine to the docker container on a QNAP System.
The guide was developed on my TS-651 running firmware 5.0.0.2055 (2022/05/31)
Note - please use the Container 0.2.1 or newer to ensure you can use the default GID for QNAP of 100.

# WORK IN PROGRESS - DO NOT FOLLOW AT THIS TIME AS IT IS INCOMPLETE
***


# Preparing the QNAP NAS
1. if the QPKG is currently installed remove it.. don't worry your recordings are safe
2. install the qnap container station app from the app center
3. Open the Container Station and let it create the `Container` Share

# Getting the necessary Information
1. If you wish to have a unique user for the DVR - Create it now through the `Control Panel -> Privilege -> Users`

![Imgur](https://i.imgur.com/4wEI6Abl.png)
![Imgur](https://i.imgur.com/ogccL5El.png)

2. Add the user to share where your recordings are stored or to be stored via `Control Panel -> Privilege -> Shared Folders` and clicking `Edit Shared Folder Permissions` button over on the left

![Imgur](https://i.imgur.com/FIJlGasl.png)
![Imgur](https://i.imgur.com/TjSDrjUl.png)

3. If the user isn't listed click `Add`

![Imgur](https://i.imgur.com/L6T9yD9l.png)

4. Make sure the user you want to use has the `RW` entry checked.
5. Once done hit Apply then Close
6. Now to get the full path to the Record Path share, open the `Control Panel -> Privilege -> Shared Folders` and clicking `Edit Properties` you will see the Path identified.

![Imgur](https://i.imgur.com/dC2b7tNl.png)

7. On installing the container station you created should be a shared Folder called `ContainerData` (you may need to open the container station at least once to create it). You will need the Path to this share also. Also make sure that your user has Read/Write access to this share similar to step 2 above
8. Now SSH to the NAS and login as an admin user and execute `id <user>` where `<user>` is the user you wish to use for the DVR. The command should return a response similar to `uid=1000(dvr) gid=100(everyone) groups=100(everyone)` keep the uid and the gid number close - we will need them later.

# Installing the Container
1. Once ready with the info open `Container Station` and select `Create`
2. Search for `demonrik` to find the `demonrik/hdhrdvr-docker` container and select `install`
3. Select `latest` for `Image version` - the default
4. You'll have to click ok for a disclaimer
5. On next dialog change the `Name` to something more meaningful for you, e.g. `MyDVR` - DO NOT select `Create` just yet

![Imgur](https://i.imgur.com/sFiLbgLl.png)

6. Scroll down the dialog and you will 







