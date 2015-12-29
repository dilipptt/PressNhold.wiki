# [How to Test Processing of Apartment Rtu Files](https://github.com/dilipptt/PressNhold/wiki/_new)

* Download Json files from Production Server from path `/reputation/media/meru/apartmentscom`.
* Download from path  /reputation/media/meru/apartmentscom
* Copy the Files to QA - Server. 
* Copy to path /reputation/media/meru/apartmentscom
* Go to path /reputation/apps/meru-server/config/ . we have apartments-rtu.conf file in this Directory.
* Using vi command, change scheduledTime in apartments-rtu.conf to 5-10 minutes ahead of PST and save it.
* Use command date in terminal to get PST time
* Restart meru server. Use command sudo restart meru-server in the Terminal.
* Check QA - Sherlock’s Log to verify if all the Files has been process successfully
* Sherlock Link : http://goo.gl/6Wa0Ar