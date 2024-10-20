*Guided Exercise #1*

# Setting SELinux to permissive:

getenforce - verifies current mode on the servera machine. It will say either Permissive or Enforcing.

To change, edit file in /etc/selinux/config with nano or vim. Change SELINUX from 'enforcing' to 'permissive' Save and verify it works by using grep \^selinux' with that same file path. 

----------

Exercise #2

# Control SELinux File Contexts.

Here we are changing the apache HTTP server to publish web content from a non-standard document root.

Make a custom directory, and echo a file into that directory and name it index.html. Then edit the httpd.conf file in /etc/httpd/conf/httpd.conf and change two occurrences of /var/www/html directory with the newly created /custom directory. Once saved, enable httpd and verify its running with systemctl.

When attempting to access serveras index.html file we made earlier, we will have access denied. SELinux context needs to be configured by using

![image](https://github.com/user-attachments/assets/33ef8ebf-5875-4b4d-87c1-bf3d30bc6a00)

We can now access the site. 



Guided Exercise #3

# Adjust SLinux Policy with Booleans

Configure Apache to publish web content from users' home directories. 
![image](https://github.com/user-attachments/assets/af46ef9a-6e06-4332-98b8-e683022dfeb9)

Once changed, enable httpd.

In another terminal ssh back into servera as student and make a new directory named 'public_html'
![image](https://github.com/user-attachments/assets/38e55f2b-c9e1-40aa-86c7-bacc420cbe70)

For Apache to show the contents in the new directory, it has to share files and subdirectories in /home/* directory. To change the /home/student directory permissions to allow Apache web service to access the new directory

chmod 711 ~

To access the site through a browser, use http://servera/~student/index.html

![image](https://github.com/user-attachments/assets/ab64047c-eb4b-413d-a62c-26f609e10923)

Change the highlighted part of the image to enabled:

setsebool -P httpd_enable_homedirs on

![image](https://github.com/user-attachments/assets/ad97138c-d31d-4273-b8ba-f2d80819c847)


Guided Exercise #4

# Investigate and Resolve SELinux Issues


Reading log files after forbidden attempt to access a web page.

use the less command against /var/log/messages.

While viewing the contents, enter '/' and search 'sealert'. This will show the SELinux failure message where you copy the suggested command. 
![image](https://github.com/user-attachments/assets/04068beb-5bd9-43db-89fb-3a3b7e82850e)

![image](https://github.com/user-attachments/assets/464c974d-a4ad-4bc0-831d-633a4acad63e)


To verify SELinux context, use 'ls -ldZ /var/www/html' httpd_sys_context_t context is appropriate for the /custom/index.html file. 


Raw Audit Messages of sealert command has info from /var/log/audit/audit.log file. Use 'ausearch' to view the file. -m option searches message type. -ts option searches based on time. This shows us the relevant process and file that cause the alert.

ausearch -m AVC -ts today

![image](https://github.com/user-attachments/assets/2adc1d41-6481-4cc7-9ac1-816e7102df09)

Similar to previous exercise, the fix is to apply the 'httpd_sys_context_t' context:

![image](https://github.com/user-attachments/assets/2f19d2e7-b962-43a2-8c2a-1aeafeaca5bb)

Now I can access the site:

![image](https://github.com/user-attachments/assets/0cf1666b-f81d-432e-bba5-70115f27e39e)


# Lab: Manage SELinux Security

Log into serverb as 'student', then try to connect to serverb/lab.html

Research and identify the SELinux issue that prevents the Apache service from serving web content.

- less /var/log/messages -> /sealert -> copy paste recommended command:

![image](https://github.com/user-attachments/assets/ad747736-b1a2-49cc-abe0-3a9117a24133)

![image](https://github.com/user-attachments/assets/faff1abf-f760-4a9a-a551-bc7450c8bc62)

Use the ls -ldZ command on the two directories found in the images above:

![image](https://github.com/user-attachments/assets/0c230ca0-c727-420b-9e8c-19658d6928a7)

Similar to exercise fix, do the same thing against the lab-content directory:

![image](https://github.com/user-attachments/assets/eec1a278-e16f-4d4b-9786-433e37e47314)

![image](https://github.com/user-attachments/assets/35d09eab-0db5-4e2f-a1ed-0669b3cbdb5d)


