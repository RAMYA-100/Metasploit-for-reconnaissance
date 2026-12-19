# Metasploit-for-reconnaissance
# Metasploit
Metasploit for reconnaissance in pentesting

# AIM:

To get introduced to Metasploit Framework and to  perform reconnaissance  in pentesting .

## DESIGN STEPS:

### Step 1:

Install kali linux either in partition or virtual box or in live mode

### Step 2:

Investigate on the various categories of tools as follows:

### Step 3:

Open terminal and try execute some kali linux commands

## EXECUTION STEPS AND ITS OUTPUT:

Find out the ip address of the attackers system
## OUTPUT:

<img width="631" height="528" alt="Screenshot 2026-12-19 162906" src="https://github.com/user-attachments/assets/f3f7b338-b99b-4a90-aba4-04eb6d67aedb" />

Invoke msfconsole:
## OUTPUT:

<img width="797" height="462" alt="Screenshot 2026-12-19 162922" src="https://github.com/user-attachments/assets/de9ddffc-28fd-4114-a325-55ce8843155d" />

Type help or a question mark "?" to see the list of all available commands you can use inside msfconsole.

<img width="1920" height="1042" alt="image" src="https://github.com/user-attachments/assets/b4b83c47-d885-43dd-a1f8-e853d47654f1" />



Port Scanning:
Following command is executed for scanning the systems on our local area network with a TCP scan (-sT) looking for open ports between 1 and 1000 (-p1-1000).
msf >  nmap -sT 192.168.1810/24 -p1-1000  (Replace with appropriate IP Address)
<img width="980" height="168" alt="image" src="https://github.com/user-attachments/assets/2af19d2c-f528-4d28-a030-79cacb047f38" />

## OUTPUT:

step4:
use the db-nmap command to scan and save the results into Metasploit's postgresql attached database. In that way, you can use those results in the exploitation stage later.
<img width="1810" height="704" alt="image" src="https://github.com/user-attachments/assets/67802ab8-cde6-4a6f-91b6-81382f959c17" />

scan the targets with the command db_nmap as follows.
msf > db_nmap 192.168.181.0/24
## OUTPUT:


<img width="1506" height="655" alt="image" src="https://github.com/user-attachments/assets/dfe4669f-3130-4163-b781-7200d04ea11d" />

Metasploit has a multitude of scanning modules built in. If we open another terminal, we can navigate to Metasploit's auxiliary modules and list all the scanner modules.
cd /usr/share /metasploit-framework/modules/auxiliary
kali > ls -l
## OUTPUT:

<img width="1920" height="1042" alt="image" src="https://github.com/user-attachments/assets/4a9d8bd0-447a-498c-85d0-91a722c39436" />


Search is a powerful command in Metasploit that you can use to find what you want to locate. 
msf >search name:Microsoft type:exploit
## OUTPUT:

<img width="1506" height="655" alt="image" src="https://github.com/user-attachments/assets/119e4c53-a1d4-4c9e-b18d-f20821b84ca8" />


The info command provides information regarding a module or platform,

Before beginning, set up the Metasploit database by starting the PostgreSQL server and initialize msfconsole database as follows:
systemctl start postgresql
msfdb init
<img width="970" height="189" alt="image" src="https://github.com/user-attachments/assets/3283fc3b-3653-4bbf-81a3-7e10f2825f48" />

## OUTPUT:




## MYSQL ENUMERATION
Find the IP address of the Metasploitable machine first. Then, use the db_nmap command in msfconsole with Nmap flags to scan the MySQL database at 3306 port.
db_nmap -sV -sC -p 3306 <metasploitable_ip_address>
  
<img width="1920" height="1042" alt="image" src="https://github.com/user-attachments/assets/3d07f65c-caaf-4220-a8d4-17909838d12a" />
<img width="1496" height="102" alt="image" src="https://github.com/user-attachments/assets/7e06b40e-eada-4b19-9325-0697c6f0d476" />



Use the search option to look for an auxiliary module to scan and enumerate the MySQL database.
search type:auxiliary mysql
## OUTPUT:
<img width="1885" height="407" alt="image" src="https://github.com/user-attachments/assets/e897d05f-3993-4f2b-b0a3-184fb4dd2ed7" />


use the auxiliary/scanner/mysql/mysql_version module by typing the module name or associated number to scan MySQL version details.
use 11
Or:
use auxiliary/scanner/mysql/mysql_version
## OUTPUT:



<img width="1890" height="689" alt="image" src="https://github.com/user-attachments/assets/5ae12acc-c6db-4aaa-b4b7-64a46e31f805" />

Use the set rhosts command to set the parameter and run the module, as follows:
## OUTPUT:
<img width="1671" height="301" alt="image" src="https://github.com/user-attachments/assets/07696f99-69b6-48f6-bdac-b3305e7ef1a5" />



After scanning, you can also brute force MySQL root account via Metasploit's auxiliary(scanner/mysql/mysql_login) module.
## OUTPUT:


<img width="1920" height="1042" alt="image" src="https://github.com/user-attachments/assets/e3ebffdb-5e85-4040-98a0-037e2e912cd0" />


set the PASS_FILE parameter to the wordlist path available inside /usr/share/wordlists:
set PASS_FILE /usr/share/wordlistss/rockyou.txt
Then, specify the IP address of the target machine with the RHOSTS command.
set RHOSTS <metasploitable-ip-address>
Set BLANK_PASSWORDS to true in case there is no password set for the root account.
set BLANK_PASSWORDS true
## OUTPUT:





<img width="1810" height="335" alt="image" src="https://github.com/user-attachments/assets/4adf34cc-9454-4ec8-95fb-1f5a11da4fc5" />

## RESULT:
The Metasploit framework for reconnaissance is  examined successfully
.
..
..

.
.
.
.
.
.
..
.
.

..
.
.
.
.

.
.

.
.

.
...
.
.

.
.

.
..
