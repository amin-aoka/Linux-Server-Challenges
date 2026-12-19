<h1>01- Process Monitoring and Termination</h1>
Source of the challenge: https://sadservers.com/newserver/saint-john

Level: Easy

Description: A developer created a testing program that is continuously writing to a log file /var/log/bad.log and filling up disk. 
This program is no longer needed. Find it and terminate it. Do not delete the log file.

OS: Debian 11

<h2>Investigation</h2>
I firstly checked the log file and noted that a log is being issued so fast 

tail /var/log/bad.log

Next i checked server status via commands below :

top 
ps aux

<h2>Solution</h2>

then, i tries to find the related process id for this bad.log file:

fuser /var/log/bad.log

as soon as i got the process id i terminated the process via command below

kill {id of the process}

<h2>Verification</h2>

i checked whether process is terminated or not via both approajced:
1_ cat command to check if new logs are being issued
2- ps -p {process id} to see if process terminated.



