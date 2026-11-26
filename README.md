DEVELOPED BY: SRIRAM ARUN S
REGISTER NUMBER: 212225040429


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
<img width="1007" height="770" alt="Screenshot 2026-11-26 165149" src="https://github.com/user-attachments/assets/2176d650-b03f-4718-a84d-68317678b2f7" />



Invoke msfconsole:
## OUTPUT:

<img width="1021" height="767" alt="Screenshot 2026-11-26 165533" src="https://github.com/user-attachments/assets/7c2fb8ab-be72-401e-b42f-e2fcc704294b" />

Type help or a question mark "?" to see the list of all available commands you can use inside msfconsole.




Port Scanning:
Following command is executed for scanning the systems on our local area network with a TCP scan (-sT) looking for open ports between 1 and 1000 (-p1-1000).
msf >  nmap -sT 192.168.1810/24 -p1-1000  (Replace with appropriate IP Address)
## OUTPUT:
<img width="1035" height="772" alt="Screenshot 2026-11-26 170427" src="https://github.com/user-attachments/assets/62a04136-d20b-4406-b29f-f4ec428b9121" />


step4:
use the db-nmap command to scan and save the results into Metasploit's postgresql attached database. In that way, you can use those results in the exploitation stage later.

scan the targets with the command db_nmap as follows.
msf > db_nmap 192.168.181.0/24
## OUTPUT:
<img width="1035" height="772" alt="Screenshot 2026-11-26 170427" src="https://github.com/user-attachments/assets/457e4a06-a8bf-412a-83cd-27826e2153be" />



Metasploit has a multitude of scanning modules built in. If we open another terminal, we can navigate to Metasploit's auxiliary modules and list all the scanner modules.
cd /usr/share /metasploit-framework/modules/auxiliary
kali > ls -l
## OUTPUT:

<img width="1027" height="755" alt="Screenshot 2026-11-26 170613" src="https://github.com/user-attachments/assets/eda1d73d-913f-4e75-ac60-970b9150806b" />


Search is a powerful command in Metasploit that you can use to find what you want to locate. 
msf >search name:Microsoft type:exploit
## OUTPUT:

<img width="1017" height="772" alt="Screenshot 2026-11-26 170945" src="https://github.com/user-attachments/assets/bee1297e-1218-4009-8cdb-3be1f83fb60f" />


The info command provides information regarding a module or platform,

## MYSQL ENUMERATION
Find the IP address of the Metasploitable machine first. Then, use the db_nmap command in msfconsole with Nmap flags to scan the MySQL database at 3306 port.
db_nmap -sV -sC -p 3306 <metasploitable_ip_address>

## OUTPUT:

<img width="1021" height="770" alt="Screenshot 2026-11-26 171525" src="https://github.com/user-attachments/assets/5b0899d8-c22e-4e96-9194-8ae7ce426005" />


Use the search option to look for an auxiliary module to scan and enumerate the MySQL database.
search type:auxiliary mysql
## OUTPUT:
<img width="1021" height="767" alt="Screenshot 2026-11-26 171628" src="https://github.com/user-attachments/assets/bda71642-575a-4860-9f16-da0fa38083c6" />


use the auxiliary/scanner/mysql/mysql_version module by typing the module name or associated number to scan MySQL version details.
use 11
Or:
use auxiliary/scanner/mysql/mysql_version
## OUTPUT:

<img width="1020" height="770" alt="Screenshot 2026-11-26 171953" src="https://github.com/user-attachments/assets/aa2debe2-cbc4-40e0-a0af-6e0fe1f9e010" />




Use the set rhosts command to set the parameter and run the module, as follows:
## OUTPUT:

<img width="1023" height="772" alt="Screenshot 2026-11-26 172054" src="https://github.com/user-attachments/assets/1ff0178e-84c9-4005-98d2-2711e070628c" />


After scanning, you can also brute force MySQL root account via Metasploit's auxiliary(scanner/mysql/mysql_login) module.
## OUTPUT:

<img width="1023" height="771" alt="Screenshot 2026-11-26 172343" src="https://github.com/user-attachments/assets/8ff39dfb-597c-4699-bb4a-7e6effb7eeb9" />



set the PASS_FILE parameter to the wordlist path available inside /usr/share/wordlists:
set PASS_FILE /usr/share/wordlistss/rockyou.txt
Then, specify the IP address of the target machine with the RHOSTS command.
set RHOSTS <metasploitable-ip-address>
Set BLANK_PASSWORDS to true in case there is no password set for the root account.
set BLANK_PASSWORDS true
## OUTPUT:

<img width="1022" height="767" alt="Screenshot 2026-11-26 172727" src="https://github.com/user-attachments/assets/c7f57b94-678c-4d73-b590-f6f37d585631" />





## RESULT:
The Metasploit framework for reconnaissance is  examined successfully
