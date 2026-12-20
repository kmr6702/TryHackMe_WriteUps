# Advent of Cyber 2026 Day 16

**Path:** Advent of Cyber

**Room:** Footprints in the Snow 

**Category:** SSH, Brute-Force Attacks 


---

## Objective

The objective of this room was to understand how SSH works, and how attackers can use brute-force attacks against SSH servers. Finally, the room covers how to detect brute-force attacks. 

---

## Steps I took:

### 1. Review the authentication logs 
I started by reviewing the authentication logs that store the SSH authentication events. Specifically, I ran `cat /var/log/auth.log.1` to get a full view of all the authentication activity that had happened. 

### 2. Narrow it down 
There are too many entries in `auth.log.1`, so I wanted to narrow down what I was looking at. In order to best narrow it down, I ran `grep "Failed password" /var/log/auth.log.1` in order to see all the failed login attempts.
After narrowing down what I was looking at, I reviewed the number of failed passwords and the time between them, which allowed me to confirm that the server was under a brute-force attack. 

### 3. Determine who the attack was targeting 
While I continued to review the failed passwords, I wanted to figure out who the brute-force attacks were targeting. I found two invalid users that were being targeted: `it-backup` and `it-admin`. 
I also wanted to determine if any accounts were breached in this attack, so I ran `grep "Accepted password" /var/log/auth.log.1`. This allowed me to see if any accounts were successfully logged into. I was able
to determine that `it-support` was accessed twice. 

### 4. What I would do next
The room did not require anything further than determining what accounts were targeted/accessed, but if this were a real attack, next I would want to isolate `it-support`. Isolating the system will prevent the attackers
from being able to move further into the system. 

---

## Tools Used
 - SSH
 - Grep
 - cat

 ---

 ## Key Takeaways 
  - Knowing how to narrow down what you are looking at can help you identify an attack faster
  - Brute-force attacks can be successful on SSH, and strong password policies should be utilized to help defend against these attacks 
  - Understand the difference between noise and an impact. Any user can mistype a password, but knowing how to differentiate between human error and an attack is a key part of cybersecurity 
  -

