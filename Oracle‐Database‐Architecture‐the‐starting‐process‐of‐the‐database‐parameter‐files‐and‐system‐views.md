  * What is the parameter file  

A parameter file is a file that stores settings, configuration values, or input parameters used by a program or system.

 * A parameter file tells the database how to behave when it starts.

1️⃣ How much memory to use

2️⃣ What the database name is

3️⃣ How many users can connect

4️⃣ Where important files are located

5️⃣ How background processes should run

 * Parameter Files = Database settings file

In Oracle Database, when Oracle starts, it first reads the parameter file. If the parameter file is missing or contains incorrect information, the database will not start.

 * Types of Perameter Files

1️⃣ PFILE (Parameter File)
   Text file (usually init.ora)

2️⃣ SPFILE (Server Parameter File)
   Binary file

 * Process of starting up database

1️⃣ Startup – Nomount

In the Nomount stage, the server reads the parameter file. By default, it reads the SPFILE, and if that is not present, it reads the PFILE. The server creates a blank structure of the System Global Area (SGA) in memory. The parameter file contains the sizes of different parts of the SGA, which are used to allocate memory accordingly. During this stage, all necessary background processes are also started.

2️⃣ Startup – Mount

In the Mount stage (using ALTER DATABASE MOUNT), the server reads the control files, whose paths are specified in the parameter file. If multiple control files exist but their contents are inconsistent, the database will fail to start. The control files contain metadata about the database, including information about all the data files, so the server learns which data files are part of the database.

3️⃣ Startup – Open

In the Open stage, the server reads the data files. If any data file listed in the control file is physically missing, the database will not start. Once all data files are successfully read, the database becomes fully available for users to access and perform operations.

 **Shutdown immediate

 PS -ef | grep prod**

<img width="727" height="184" alt="image" src="https://github.com/user-attachments/assets/53182d03-cd3b-4452-af9d-d0aebf9915f7" />

No output. Only the process of the grep command.

 **Startup nomount

PS -ef | grep prod

<img width="1366" height="531" alt="image" src="https://github.com/user-attachments/assets/4b92c7d1-cc8b-4b31-bcb0-f84378019076" />

Many output. Many processes of prod database.

<img width="1356" height="530" alt="image" src="https://github.com/user-attachments/assets/007c2abb-bb63-4b6e-8fca-f99a1fc1f74b" />

All the background processes, such as Log Writer (LGWR), Checkpoint (CKPT), and Database Writer (DBWn), are started during database startup. For DBWn, there can be multiple instances, and their numbers indicate which specific writer process they are.

Alter database mount;

<img width="627" height="112" alt="image" src="https://github.com/user-attachments/assets/50de9c41-8ab6-43ff-96c2-8594b76e25f9" />

Mount state server read control file

Alter database open;

<img width="727" height="97" alt="image" src="https://github.com/user-attachments/assets/e0dd9b0a-fe90-4b15-9ab2-97189e1a6044" />

Mount state server read control file..

Alter database open;

<img width="721" height="94" alt="image" src="https://github.com/user-attachments/assets/ae454b4a-3026-4b77-8c9c-62536de0c260" />

Open state

Startup command has these 3 process run together.

Show parameter control_files;

<img width="723" height="170" alt="image" src="https://github.com/user-attachments/assets/b91a1bcf-9bf0-4a7d-812e-589a219a34c8" />

  **Two Types of Views in Oracle**

1) Dynamic View (V$ Views): Dynamic views take data from memory and control files.
Therefore, the database can display data even in the MOUNT state.
Any view starting with V$ is called a dynamic performance view.
(Eg. V$DATABASE, V$INSTANCE, V$SGA)

2) Static View (Data Dictionary Views): Static views take data from data files.
Therefore, they can display data only when the database is in the OPEN state.
Any view starting with DBA_, ALL_, or USER_ is called a static (data dictionary) view.
(Eg. DBA_TABLES, ALL_OBJECTS, USER_TABLES)

**CHANGE PARAMETER **
***

Show parameter spfile;
***
Alter system set processes=400 scope=spfile;

All the value written in dynamic view are taken from control files. And all the parameter values are written in parameter file. This command will change that value from 300 to 400. The scope spfile means that the change will be done in parameter spfile itself.

Alter system set processes=400 scope=memory;

We can also do that. This will not change the parameter value in the spfile itself but in the database memory. This means that the change will be in effect until the database keeps running. If the database restarts then in the time of restart the database will read the old value of the parameter written in the control file. So the change will be temporary.

Alter system set processes=400 scope=both;

We can also change them both at the same time.

We always change the parameter at the demand of client. Some parameter change will not affect immediately. Some change required database restart.

But in this case the scope memory will not work. This is why:

Select name, type, value, ISSYS_MODIFIABLE from v$parameter where lower(name) like 'process%';

<img width="724" height="196" alt="image" src="https://github.com/user-attachments/assets/e0786b2d-059c-441c-9315-13df7eb144c2" />

How to know Downtime Required or not?

Step 1:

SELECT name, ISSYS_modifiable From v$parameter Where name = 'parameter_name';

There are 3 values for ISSYS_MODIFIABLE:

***
False means the process needs restart of database to get the effect of changes.

***
Immediate means the changes will be done immediately.

***
Deferred means it will not require a database re-start just the session restart (log out and log in) to get in effect.

***
so always check issys_modifiable column.

Step 1:

Show parameter processes;

step 2 :

Check if static or dynamic.

**Step 3 and

Important: If someone comes to me and asks for a process change. Then first check the processbto find whether it needs a database restart to go in effect. If it needs a restart go to management and asks for their permission first for a downtime. (the server will be shutdown then). If the permission is granted then only restart the database.

Step 4 : Change parameter :

Alter system set processes=400 scope=spfile;

This change will only get affected after database restart.

<img width="723" height="359" alt="image" src="https://github.com/user-attachments/assets/27e4da3f-7433-4259-bbc3-304dbf73225e" />

<img width="724" height="70" alt="image" src="https://github.com/user-attachments/assets/9bd7d2ce-52d0-4ba9-a77b-3ae6a765789d" />

<img width="720" height="254" alt="image" src="https://github.com/user-attachments/assets/00f116bd-a426-4513-b449-6bd3a1b1d7b8" />

<img width="722" height="148" alt="image" src="https://github.com/user-attachments/assets/a7d74a4a-748a-4bc6-b478-00b911c56303" />

<img width="1029" height="32" alt="image" src="https://github.com/user-attachments/assets/a59041b8-69b0-4763-8d9b-27e0f4e5e04b" />

Because to change the value of parameter processes the database needs a restart anyway. So even if the change scope is in memory it will not take effect without restart. And a change in memory scope is temporary which is gone the moment the database restarts. So in this case the scope memory is useless. Scope memory will only work with those parameters whose issys_modifiable value is immediate

<img width="729" height="431" alt="image" src="https://github.com/user-attachments/assets/ab300371-47cb-4c58-bcab-9cf47731f0b3" />

