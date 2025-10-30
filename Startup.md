PARAMETER & PASSWORDFILE:

# 1. Create pfile from spfile to location /home/oracle/init<sid>.ora?
## Ans : To create we can use this below statement

<img width="940" height="229" alt="image" src="https://github.com/user-attachments/assets/46e122d4-0787-4955-bf83-4741a55a5bc0" />
 

## To verify,

<img width="940" height="431" alt="image" src="https://github.com/user-attachments/assets/23011aca-d0ee-4073-b090-348f07c11574" />

 
# 2. Create password file with sys password as oracle1?
## Ans : For this we need to be in dbs location.
 
<img width="709" height="73" alt="image" src="https://github.com/user-attachments/assets/30db943b-669e-43c1-9bad-71c153c2e648" />


## Here we need to set password, but it may give error like this.
 
<img width="940" height="58" alt="image" src="https://github.com/user-attachments/assets/c2341c8d-53d7-4b5c-8f02-104237a84eaa" />


## To fix this, we need to force as well as set format.
## I have already created backup of original password file and have checked the format.
 
<img width="940" height="64" alt="image" src="https://github.com/user-attachments/assets/80b88044-9fb2-44db-a0c7-0282bbb156a2" />


## Then I have set the password.
 
<img width="940" height="83" alt="image" src="https://github.com/user-attachments/assets/b135f2b7-669a-4e38-ad9f-94170be0acfb" />


## To verify,

<img width="940" height="430" alt="image" src="https://github.com/user-attachments/assets/a1167656-8d66-4d4b-990b-61cfea54458f" />

 

# 3. Create parameterfile in different location /u01 and start the DB  to up and running condition?
## Ans : Lets create pfile in /u01
 
<img width="829" height="184" alt="image" src="https://github.com/user-attachments/assets/20e00408-cb0c-4f4c-882c-7603cfbc2568" />


## Then we need to shutdown the database.

<img width="431" height="233" alt="image" src="https://github.com/user-attachments/assets/2c523e06-a8d0-40d1-b680-0870b1b8285f" />
 

## Now, lets start the database with this created pfile.

<img width="940" height="342" alt="image" src="https://github.com/user-attachments/assets/e6a7eff7-4c29-4ac1-9aee-4dd0e2bb4516" />
 

# 4. How to check all parameters associated with database?
## Ans : There are two ways to check for this.
## By SHOW
 
<img width="940" height="705" alt="image" src="https://github.com/user-attachments/assets/ce42260a-f57b-4470-8ab6-043ae4d1c063" />


## And another by v$
 
<img width="915" height="965" alt="image" src="https://github.com/user-attachments/assets/5b6b45ec-d82c-4d4d-94d4-0145797bd54b" />


# 5. How to change specific parameters with Scope=both/spfile/memory?
## Ans : 
## For Scope = spfile,
## The value will get updated only when we bounce the database i.e restart the database.
## Let’s try to change processes from 400 to 350.
 
<img width="885" height="409" alt="image" src="https://github.com/user-attachments/assets/cb6e7edb-5720-41d4-bd7c-b0af0cd431fa" />

<img width="798" height="128" alt="image" src="https://github.com/user-attachments/assets/4f1a2b3b-1ce1-4c59-8562-67268ca3f64f" />

 
## This got altered but will get updated only when the database restart.

## For Scope=memory, 
## The value will get updated immediately but temporarily which means when the database restart the value will get flushed.
## Let’s try to change value of sql_trace.
 
<img width="909" height="165" alt="image" src="https://github.com/user-attachments/assets/1abb9dd6-16eb-4bef-aa14-d7bdb7e0b0e9" />

 
<img width="820" height="103" alt="image" src="https://github.com/user-attachments/assets/3429661d-b661-4f15-a359-ff5a0ec54d02" />

<img width="889" height="170" alt="image" src="https://github.com/user-attachments/assets/b3458d12-c4d7-44c4-8961-20abc73f9a0c" />



## This got altered but will be flushed if the database restart.

## For Scope=both, 
## The value will get updated immediately as well as when we bounce the database, the value will remain.

## Lets try to change back the value of sql_trace.

<img width="821" height="128" alt="image" src="https://github.com/user-attachments/assets/0b00d833-79d4-44eb-915f-dbd97940f247" />

 

## This got altered and will remain with same value, even if we bounce the database.

# 6. How to check which parameter files required DB bounce for the changes to get reflected?
## Ans : We will get to know this from v$parameter view, with column name “issys_modifiable”.

 
<img width="940" height="305" alt="image" src="https://github.com/user-attachments/assets/2c5b3ca9-aa01-4594-9207-6882ed090c75" />


## In this, we need to focus on “ISSYS_MODIFIABLE” column.
## ISSYS_MODIFIABLE = FALSE, restart required.

<img width="846" height="189" alt="image" src="https://github.com/user-attachments/assets/c7705cf3-26ba-4351-b3f1-90719388d887" />
 

# 7. How to check which parameter files can be changed dynamically?
## Ans : In this, we need to focus on “ISSYS_MODIFIABLE” column.
## ISSYS_MODIFIABLE = IMMEDIATE, changed dynamically.
 
<img width="854" height="573" alt="image" src="https://github.com/user-attachments/assets/207b675e-31a3-47c5-bb5b-34cbc32a44a7" />


# 8. How to check which parameter files cannot be changed?
## Ans : In this, we need to focus on “ISSYS_MODIFIABLE” column.
## ISSYS_MODIFIABLE = DEFERRED, cannot be changed.


## SQL> select name, issys_modifiable from v$parameter;
 
<img width="670" height="69" alt="image" src="https://github.com/user-attachments/assets/8035391a-8a8b-4587-b6ab-15e9b307d046" />

