# Welcome to the sarbox wiki!

## Generate Sar Log

To collect sar statistics from an environment, use below syntax

`[user@host ~]# sar -A 30 2 > sar_linux.log`

“30 2” reports for every 30 seconds a total of 2 times, written in sar_linux.log.

Sar log file would like below

[[https://github.com/sumitbiswasgit/sarbox/blob/master/Help_Images/0SarLog.jpg|alt=SampleSarLog]]

Line# 1 and # 2 are Host Description.

Lines# 3 to # 13 are first set of sar data for Count# 1 with 30 seconds interval.

Lines# 15 to # 25 are second set of sar data for Count# 2 with 30 seconds interval.
## Access SarBox
`java -jar -Xms1g -Xmx1g SarBox.jar`

or double click SarBox.jar in Windows alike

## Initial SarBox screen

[[https://github.com/sumitbiswasgit/sarbox/blob/master/Help_Images/1Start_Screen.jpg|alt=SarBox Initial Screen]]

To open a project, click File -> New Project

Select Sar_linux.log and click Open

[[https://github.com/sumitbiswasgit/sarbox/blob/master/Help_Images/2SelectSarLog.jpg|alt=SarBox Select Sar Log]]

## Configuration

Enter the values as required. Descriptions are provided below.

[[https://github.com/sumitbiswasgit/sarbox/blob/master/Help_Images/3SelectSetting.jpg|alt=SarBox Select Setting]]

> It converts “absolute timestamp” to “relative timestamp”. I.e. 10:21:50 AM is converted to Thu Jan 01 10:21:50 IST 1970. This will be followed for all other lines in sar log.

> Relative Timestamp is required because there is no date in selected sar log and the log can run for more than 1 day in which case time will be repetitive. In order to maintain the sequence of sar data, a relative date is added based on their occurrence in sar log.
