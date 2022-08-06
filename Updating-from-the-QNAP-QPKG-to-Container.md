Welcome to the Guide for those wishing to move from the now end of life QPKGs I used to create for the HDHomeRun DVR engine to the docker container on a QNAP System.
The guide was developed on my TS-651 running firmware 

# Preparing the QNAP NAS
* if the QPKG is currently installed
  - delete the QPKG from the app center
  - keep the created user hdhomerundvr
* install the qnap container station app from the app center

# Getting the necessary Information
* If not using the hdhomerundvr user then create a user if none exists that you need
  - if you are creating a new user, then remember to give them write access to the Record Path share
* Get the user and group ID information for user you want to store the recordings for
* Get the full path to the container data share
* Get the full path to the Record Path share

# Installing the Container
Once ready with the info open Container Station


