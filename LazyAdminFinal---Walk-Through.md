# 1. Let start enumeration - While this runs I always like to hit port 80 first
* `nmap -A -T4 -sV -sC -p- 10.10.X.X -oN scan.txt` (I know its not the best or fastest)
* *  ports 22 & 80 are open
(screenshot)

## While the above task is running being that port 80 was open I launched gobuster
* `gobuster dir -u http://10.10.X.X -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt`
  * Looks like there is a hidden directory, lets see whats there
(screenshot)

## Looks like a CMS system, Lets Google it
* After an hour or so of trying to look on the github page for default login creds and looking for login bypass exploits I finally found this article on exploitdb.com
* https://www.exploit-db.com/exploits/40718 
* Basically just browse to the backup file
  * http://10.10.X.X/content/inc/mysql_backup/ Download the file and look for the login username and password
* It appears the admin username is: manager
  * the password is hashed: 42f749ade7f9e195bf475f37a44cafcb
(screenshot)

## Lets go over to crackstation.net and see if its there.... Yep
(screenshot)

## Where in the admin portal!
(screenshot)

