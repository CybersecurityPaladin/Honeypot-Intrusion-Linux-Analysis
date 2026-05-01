# INVESTIGATION

❗️Before starting, please ensure that you have read the [README.MD](README.md)

### **OVERVIEW**

Linux system was investigated using auth.log, apache logs, and system logs to reconstruct attacker activity and compromise timeline.

### **ANALYSIS**
To understand what is happening, we need to build a timeline from various useful data.

For a proper investigation, we first want to understand what the folder contains. 
The most interesting file, however, is **auth.log**. We will start with it, because it contains login records. That means we can use the keyword *“Accepted”* to determine which service the system is using. We can see that it is SSH.
![Screenshot](screenshots/1.png)

To determine the victim’s operating system, we can look at the head of the `messages` file, since it usually contains system-related events.
![alt text](screenshots/2.png)

The majority of failures were for the root user. I then confirmed successful access with:  
`grep "Accepted password for root" auth.log`   

Using this command, we can also determine that the highest number of attempts came from 219.150.161.20.
![Screenshot](screenshots/3.png)

To determine how many attackers (unique IP addresses) successfully accessed the system after initial failed attempts, I will use the following command:
![alt text](screenshots/4.png)

Let’s dive into the apache2 folder to understand how many requests were sent. Using the command `cat www-access.log | wc -l`, we can see that 365 requests were made.

How do we determine how many rules were added to the firewall? We need to know that there is a command called iptables, which is used to configure firewall rules.
![alt text](screenshots/5.png)

In the dpkg.log file, we can check which interesting packages were installed.
Screenshot
In our case, it is the nmap utility used for asset scanning.
![alt text](screenshots/6.png)

Let’s also check for any warning messages. These are usually found in daemon.log.
It turns out that **mysql.user contains 2 root accounts without passwords**
![alt text](screenshots/7.png)

Next, we see that multiple accounts were created on the system.
By analyzing the user creation logs, we identify several entries, one of which stands out with the timestamp April 26 at 04:43:15.
This entry indicates the creation of a new user.
From this record, we determine that the user is **wind3str0y**. 

We also notice that some attackers were using a proxy for scanning.
By analyzing the web server logs and focusing on the user-agent field, we identify a suspicious value.
It turns out to be **pxyscand/2.1**
![alt text](screenshots/8.png)


### **INCIDENT TIMELINE**

 1. Attacker starts with SSH brute-force against the target system
 2. One of the credentials works, and SSH access is gained
 3. Reconnaissance is performed internally, including installation of nmap
 4. External scanning and interaction with services is observed in Apache logs
 5. Attacker tries to hide activity using a proxy (pxyscand/2.1 user-agent)
 6. Activity continues from multiple external IPs
 7. Misconfiguration (MySQL root without password) increases impact and exposure

### **CONCLUSION**

System was compromised via SSH brute-force.
Attackers gained root access, performed reconnaissance, and established persistence.

