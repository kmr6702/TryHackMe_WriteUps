# Hacker Holidays 2026 Day 6

**Path:** Hacker Holidays 

**Room:** Overheard at Breakfast

**Difficulty:** Easy

**Category:** OSINT

**Tags:** OSINT, Social Media, Hashing 


---

## Objective

The objective is to use Open Source Intelligence to find **Lambo's** hidden social media account. 

---

## Steps I took:
### 1. Download the task file 
I started by downloading and opening the PNG file that was provided on the room card. The picture showed a screenshot of a Discord conversation between **Lambo** and **Ponzi**. 

### 2. Determine the social media site
I read through the short conversation, in which **Lambo** and **Ponzi** were discussing social media handles. **Lambo** mentioned that there was a free tool that connected all his social media accounts before he deleted them all. **Lambo** mentioned that the best mode of communication was his email, which he provided. 

I hadn't known of any tool starting with "G" that connects various social media sites, so I went to Google and searched exactly what **Lambo** had said about the tool. This led me to **Gravatar**.

### 3. Find Lambo's account 
After I had found the site that I thought **Lambo** was talking about, I Googled how to search on **Gravatar** by email; it led me to a **Gravatar** page to search by email. I then typed in **Lambo's** email address that had been on the screenshot. **Lambo's** account popped up with the Avatar Image, Profile URL, Email Hash, and Avatar URL. I was able to copy the Profile URL and open it in a new tab. This provided **Lambo's** profile. 

### 4. Decode the string 
On **Lambo's** profile, there was a long string of characters that looked like the encoded strings I had seen previously. I went to CyberChef and pasted in the string, which returned the information necessary to complete the room.  
---

## Tools Used
 - CyberChef
 - Gravatar 

 ---

 ## Key Takeaways 
  - A simple search engine may be the best first place to look
  - Any piece of personal information, including a name or email address, can be used for OSINT
  - OSINT requires both knowledge of tools and sites, as well as being comfortable exploring new sites and tools
  - Even something as simple as a single letter may be enough to get started 
