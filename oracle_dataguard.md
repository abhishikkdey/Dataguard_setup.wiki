# oracle dataguard setup

setting up static ip address in primary vm primary db = whale 192.168.56.10

<img width="797" height="578" alt="image" src="https://github.com/user-attachments/assets/22d8a0b5-67a0-4f54-b4c8-8cd4c4fe6d77" />

setting up static ip address in primary vm primary db = whale_standby 192.168.56.11

<img width="866" height="605" alt="image" src="https://github.com/user-attachments/assets/471dca71-bd12-4fe3-ab95-c7a001db1e30" />

# configure listener and tns in primary db ip 192.168.56.10

# configure listener and tns in primary db ip 192.168.56.11

<img width="726" height="249" alt="image" src="https://github.com/user-attachments/assets/1a97c470-58ef-434d-bdbb-5467566d8cdc" />

<img width="576" height="137" alt="image" src="https://github.com/user-attachments/assets/465fcd6a-1b23-4f2f-b13b-0db4974015fa" />

# 'ALTER DATABASE FORCE LOGGING;'

# 'ALTER SYSTEM SET STANDBY_FILE_MANAGEMENT=MANUAL scope=both;'

<img width="1201" height="200" alt="image" src="https://github.com/user-attachments/assets/58357208-9050-4419-8a88-61af308cbf9b" />


<img width="523" height="112" alt="image" src="https://github.com/user-attachments/assets/4244243b-67a4-474e-96e7-76f185274f22" />

<img width="534" height="119" alt="image" src="https://github.com/user-attachments/assets/5beeea72-5386-4177-aae5-ce40265dab0d" />


 ALTER DATABASE ADD STANDBY LOGFILE THREAD 1 GROUP 4 ('/u01/app/oracle/oradata/whale/standby_redo04.log') SIZE 200M;

 ALTER DATABASE ADD STANDBY LOGFILE THREAD 1 GROUP 5 ('/u01/app/oracle/oradata/whale/standby_redo05.log') SIZE 200M;

 ALTER DATABASE ADD STANDBY LOGFILE THREAD 1 GROUP 6 ('/u01/app/oracle/oradata/whale/standby_redo06.log') SIZE 200M;


'alter system set LOG_ARCHIVE_DEST_2='SERVICE=whales NOAFFIRM SYNC VALID_FOR=(ONLINE_LOGFILES,PRIMARY_ROLE) DB_UNIQUE_NAME=whales';'

'alter system set LOG_ARCHIVE_CONFIG='DG_CONFIG=(whale,whales)';'

'alter system set LOG_ARCHIVE_MAX_PROCESSES=30;'

'alter system set REMOTE_LOGIN_PASSWORDFILE=exclusive scope=spfile;'


<img width="497" height="301" alt="image" src="https://github.com/user-attachments/assets/dd700a56-f64a-4a35-a02b-913b42983f92" />


'select name,open_mode,database_role,protection_mode from v$database;'


<img width="706" height="132" alt="image" src="https://github.com/user-attachments/assets/943139a9-5a13-440f-84fd-fe425c7da3db" />

# primary database take the backup

# send the pasword file to standby dbs location

scp orapwwhale oracle@192.168.56.11:/u01/app/oracle/product/19.0.0/dbhome_1/dbs

'vi initwhales.ora' in standby side

*.db_name='whale' standby side

## standby side
 mkdir -p  /u01/app/oracle/admin/whales/adump
  mkdir -p  /u01/app/oracle/oradata/whale
  mkdir -p  /u01/app/oracle/fast_recovery_area/whale
  mkdir -p  /u01/app/oracle/fast_recovery_area/whales


<img width="758" height="239" alt="image" src="https://github.com/user-attachments/assets/ffb9f944-817a-4f77-8ef1-5f8d4803bcdd" />

<img width="659" height="103" alt="image" src="https://github.com/user-attachments/assets/b1131e8e-e2a9-4fd0-92ab-f0ed6e464587" />

<img width="676" height="115" alt="image" src="https://github.com/user-attachments/assets/4a688b2d-6353-4efc-ae84-6cd31682c8bc" />

## ' recover managed  standby database disconnect from session;'

Media recovery complete

<img width="1213" height="320" alt="image" src="https://github.com/user-attachments/assets/3e279ad2-e9c1-4230-a1d1-0e1b0efa95fd" />

<img width="704" height="257" alt="image" src="https://github.com/user-attachments/assets/b249e583-9a12-4d8e-afd2-4334917c039e" />



ALTER SYSTEM SET LOG_ARCHIVE_DEST_2=' ';

# this cancel oracle redo log tarnafer to dest2

## Oracle removes that destination configuration.
Meaning:

redo shipping to standby stops
DEST_2 becomes empty
Data Guard transport for that destination is disabled
Common use cases

DBA may use it when:

Removing standby database
Reconfiguring Data Guard
Troubleshooting redo transport issue
Switching to another standby
Temporarily stopping redo shipping

<img width="728" height="310" alt="image" src="https://github.com/user-attachments/assets/749ccfdc-a730-4adb-bfd7-91b974a84c3d" />









