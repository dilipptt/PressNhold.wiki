# [How to Test Processing of Apartment Rtu Files](https://github.com/dilipptt/PressNhold/wiki/_new)

* Download Json files from Production Server from path `/reputation/media/meru/apartmentscom`.

* Copy those Json Files to QA Server to path `/reputation/media/meru/apartmentscom`. 

* Open **apartments-rtu.conf** file using **vi** command which is located in path `/reputation/apps/meru-server/config/`

* Change scheduledTime in **apartments-rtu.conf** file to 5-10 minutes ahead of current PST time and save it. Use command **date** in terminal to get PST time. 

* Restart meru server. Use command sudo **restart meru-server** in the Terminal.

* Check QA Sherlock’s Log to verify if all the Files has been process successfully. Sherlock Link : http://goo.gl/6Wa0Ar