# Advent Of Cyber 2026 Day 1

**Path:** Advent of Cyber

**Room:** Who's Home

**Category:** User Accounts, Windows


---

## Objective

The objective of this room is to determine which account(s) should not be present on the system.

---

## Steps I took:
### 1. Open the User and Groups menu
I started by accessing the list of users and groups in the system.
### 2. Determine which users are administrators 
I then checked the administrator group. An unauthorized account would most likely be an admin account since it has access to the full system. 
### 3. Search the Event Log for new user creations
I filtered the event log by the Event ID `4720` (a new user account being created) and found three entries 
* `vihari` created `buzz` on 11/30 at 10:05
* `Administrator` created `betti_user` on 11/29 at 23:47
* `vihari` created `holly` on 11/18 at 11:20 
### 4. Search the Event Log for user logins
Based on the information provided to me, I know that at 18:00 on 11/30, everyone left Wareville, so I focused on activity present after that time. I filtered by Event ID `4624`, and I found 4 account logins logged after that time. 
* `vihari` logged in remotely on 11/30 at 22:15
* `svc_backup` was a system login on 12/1 at 2:00
* `betti_user` logged in remotely on 12/1 at 3:12
* `McSkidy` logged in locally on 12/1 at 8:00
### 5. List the suspect accounts
I identified all recently created accounts and all accounts that had activity after the expected time.
* `vihari`
* `Administrator`
* `betti_user`
* `holly`
* `buzz`
* `svc_backup`

*(Note:  McSkidy_Admin is the account that I am using, so it was exluded)
### 6. Explore deeper to determine account legitimacy 
I read my email and explored the notice board to figure out which users are supposed to be on the system. 

#### vihari
After reading my email, I learned that Vihari is the IT lead. This explains why they have an Admin account, and why they create both Holly and Buzz's user accounts. Vihari was announced as an award winner via email at 15:42 on 11/30, which explains why they might log in to the system on 11/30 at 22:15 

#### holly 
Holly's account was created by Vihari during normal business hours and was created as a user account and not an Admin account. We also have an email from Holly in our inbox with an out-of-office message. 

#### buzz 
Buzz's account was created during normal business hours by Vihari. Buzz's account was created as a user account and not an admin account. There was an email in our inbox from 11/25 assigning us as Buzz's Secret Santa, which is before Buzz's account was created, but when I checked the notice board, there was a note about it being Buzz's first day. This helped explain why he was involved in Secret Santa, even before his start date. 

#### svc_backup 
This account's login was coded as a service login (Logon Type 5), and on the notice board there was a notice from IT that the system backups run at 2:00 every day, which corresponds with the login time for the account. 

#### Administrator 
This is a built-in account; it is noted on the notice board that no one should be using. 

#### betti_user 
This was the only account not created by Vihari, but instead was created by the built-in `Administrator` account. This account itself was created as an administrator account, not just a user account. 

### 7. Disable the suspicious account 
Due to TryHackMe's rules regarding not sharing questions, I will not state which account is the suspicious account. However, after confirming which account was unauthorized, I used the User and Groups menu to disable the account and received the flag to complete the room. 

---

## Tools Used
 - Windows User and Groups menu 
 - Windows Event Viewer
 ---

 ## Key Takeaways 
  - Pay attention to the time when events occur; a normal event can become suspicious depending on the time it occurs. 
  - Account permissions are important; be aware of who has admin privileges. These accounts can cause the most damage. 
  - Be aware of what's happening around you, not just in cyberspace; being aware of when there are new employees can help explain new accounts. 
