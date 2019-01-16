### Webacula is a opensource web interface for manage one the most popular backup software of the world, the Bacula Backup

The original developer seems to have abandoned the project as there have been no updates since October 2014

Original Repository: [https://github.com/tim4dev/webacula](https://github.com/tim4dev/webacula)

Current Repository: [https://github.com/wanderleihuttel/webacula](https://github.com/wanderleihuttel/webacula)
<br/><br/>

This is a fork of Webacula with some modifications that were not commited in original repository and many others:
- Huge speed improvement in restore file selection (https://github.com/tim4dev/webacula/pull/4 and https://github.com/bareos/contrib-webacula/commit/cecacf944c57a3f4a966a3d6a9aab20d57ba6149)
- Minor changes in styles CSS
- A small changes in layout of volume/pools
- Better method to convert bytes to humanreadable
- Added new setting days_to_show_jobs_terminated feature (Terminated jobs can show more than 1 day) (https://github.com/tim4dev/webacula/pull/8)
- Added new setting date_format and and datetime_format (Option to modify date/time format)
- Better translation for Brazilian Portuguese (pt_BR)
- New field to show when volumes will expire.
- Set default password for root: bacula (just leave 'webacula_root_pwd' empty in db.conf)
- New feature. Menu option to show the schedules
- Compatible with PHP <= 7.3.0


Some screenshots:

![](https://github.com/wanderleihuttel/webacula/blob/master/screenshot/001.png)
<br/>
![](https://github.com/wanderleihuttel/webacula/blob/master/screenshot/002.png)
<br/>
![](https://github.com/wanderleihuttel/webacula/blob/master/screenshot/003.png)
<br/>
![](https://github.com/wanderleihuttel/webacula/blob/master/screenshot/004.png)
<br/>