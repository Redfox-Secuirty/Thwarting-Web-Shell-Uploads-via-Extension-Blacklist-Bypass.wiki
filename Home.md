At the forefront of cybersecurity lies an ever-present battle between web defenders and attackers; one such battleground is file uploads - an integral component of many web applications that, if neglected properly, can become an entryway for cyber threats to enter. Uploading web shells without authorization stands out as one particularly risky tactic that allows attackers to gain entry to web servers; this comprehensive guide explores this innovative method of bypassing extension Denylisting to upload web shells while providing information on both its mechanics as well as strategies necessary to combat it.

# **The Threat Landscape: Extension Blacklists and Their Vulnerabilities**

To secure file upload features, developers often employ extension blacklists, which prohibit the upload of files with extensions (.php, .exe, .js, etc.) known to be executable or harmful. This security measure aims to prevent the direct upload of scripts that could be executed on the server to initiate a web shell or other forms of attacks. However, reliance on blacklisting specific extensions can be an Achilles' heel if not implemented with a deep understanding of the underlying server behavior and potential bypass techniques.

## **Anatomy of a Blacklist Bypass Attack**

Bypassing an extension blacklist is not about brute force; it's an art that combines creativity with technical acumen. Here’s how attackers typically orchestrate this type of bypass:

> * **Initial Reconnaissance:** Every attack begins with reconnaissance. Attackers upload harmless files to probe the application's response, looking for clues about the server’s software and its configuration.

> * **Server Type Identification:** Knowing whether an application is hosted on Apache, Nginx, or another server type is crucial. Each server type has unique characteristics and configuration files (.htaccess for Apache, for example) that can be exploited.

> * **Manipulating Server Behavior:** For Apache servers, an attacker might upload a .htaccess file with directives that force the server to interpret files with a custom, non-standard extension (like .l33t) as executable PHP files. This step is about outsmarting the server into defying its own rules.

> * **Crafting and Uploading the Web Shell:** With the pathway cleared, the web shell can be uploaded using the newly allowed extension. This web shell can then act as a gateway for the attacker to execute commands, steal data, or further compromise the server.

### **Fortifying Defenses Against Extension Blacklist Bypass**

The prevention of such attacks necessitates a layered and nuanced approach to security. Here are essential strategies:

> * **Robust File Validation:** Employ stringent validation on both the client and server sides. This includes verifying the file extension, MIME type, and the content of the file to ensure it doesn't contain executable code.

> * **Use of Whitelisting:** Instead of blacklisting, define a list of acceptable file types (whitelisting). This approach significantly narrows the window of opportunity for attackers by only allowing known-safe file types.

> * **Security Configuration:** Harden server configurations to disallow the execution of scripts in directories writable by the web server. Settings should ensure that even if a malicious file is uploaded, it cannot be executed.

> * **Regular Updates and Audits:** Keep the server and all web applications up to date with the latest security patches. Regularly audit your configurations and conduct penetration testing to identify and remediate vulnerabilities.

Practical:

Goal: Find carlos’s secret
 
Lab URL: https://portswigger.net/web-security/file-upload/lab-file-upload-web-shell-upload-via-extension-blacklist-bypass

> * Navigate to “My account” tab.

![image](https://github.com/Redfox-Secuirty/Thwarting-Web-Shell-Uploads-via-Extension-Blacklist-Bypass/assets/173128884/e0dddbb3-5142-498f-9e8b-791726d92d89)

> * Login with the default credentials (wiener: peter).

![image](https://github.com/Redfox-Secuirty/Thwarting-Web-Shell-Uploads-via-Extension-Blacklist-Bypass/assets/173128884/c39b77b8-6a99-4a88-9e7b-957bc282626a)

> * Try uploading a image file with .png extension and you may notice that you are successfully able to upload an image file.

![image](https://github.com/Redfox-Secuirty/Thwarting-Web-Shell-Uploads-via-Extension-Blacklist-Bypass/assets/173128884/b7ce0daa-67f8-437e-8596-b261b99bff5d)

> * During penetration testing, an attempt to upload a web shell with a “.php” extension may initially seem futile due to server restrictions on allowable file extensions. This limitation often leads to a moment of discouragement, where many might consider abandoning this avenue of attack. However, for those testing Apache servers (in this lab), the presence of a ".htaccess" file can be a game-changer. This configuration file for Apache allows for detailed management of server behavior, including how file types are handled. By crafting a custom ".htaccess" file, pentesters can redefine server rules to accept and execute files with non-standard extensions, effectively bypassing the extension blacklist. This method highlights the importance of understanding server specifics and leveraging them to circumvent seemingly strict upload policies.

> * Next go back to the “My Account” tab.

> * Upload any text file.

![image](https://github.com/Redfox-Secuirty/Thwarting-Web-Shell-Uploads-via-Extension-Blacklist-Bypass/assets/173128884/ba62ec7e-6769-4247-805a-7ce1b81c49b2)

> * Intercept the “Upload” request using Burp Suite.

![image](https://github.com/Redfox-Secuirty/Thwarting-Web-Shell-Uploads-via-Extension-Blacklist-Bypass/assets/173128884/a9c60ede-53e3-4003-9fe8-eb7204be8b6e)

> * Observe the file name parameter and remove any contents of the original file.

![image](https://github.com/Redfox-Secuirty/Thwarting-Web-Shell-Uploads-via-Extension-Blacklist-Bypass/assets/173128884/d41001a6-b530-42f2-ba17-16f7af5c2d29)

> * Change the filename parameter to “.htaccess” and add the following in the body of the request AddType application/x-httpd-php .l33t and click “Forward”.

![image](https://github.com/Redfox-Secuirty/Thwarting-Web-Shell-Uploads-via-Extension-Blacklist-Bypass/assets/173128884/42956348-817a-4eaa-83cc-51e4df28cf2f)

> * This step involves modifying the request to upload a ".htaccess" file, instructing the server to treat files with the custom ".l33t" extension as executable PHP scripts, thereby bypassing the restriction on executing files with standard executable extensions

> * Next go back to the file upload page, upload a random “image” file with “.png” extension and intercept the upload request.

> * Change file name parameter to “exploit.l33t”, Add the following <?php echo file_get_contents('/home/carlos/secret'); ?> to the body of the request and click “Forward”. 

![image](https://github.com/Redfox-Secuirty/Thwarting-Web-Shell-Uploads-via-Extension-Blacklist-Bypass/assets/173128884/e63d144f-d7df-4315-94b7-3bb9121aa083)

> * This step updates the file name in the request to "exploit.l33t" and incorporates a PHP script  into the request body. You may change this script to any php shell code according to your need in real world scenarios). In our case this script is designed to read and display the contents of the file located at '/home/carlos/secret'.

> * Go back to the “My Account” tab, Right-click the image icon and select the “Open image in new tab”.

![image](https://github.com/Redfox-Secuirty/Thwarting-Web-Shell-Uploads-via-Extension-Blacklist-Bypass/assets/173128884/eb0d8e24-ff4c-49b5-93b5-a3a0916dd3f4)

> * Observe that we retrieve the goal of this lab that is to retrieve the carlos’s secret.

![image](https://github.com/Redfox-Secuirty/Thwarting-Web-Shell-Uploads-via-Extension-Blacklist-Bypass/assets/173128884/1c699a1e-b562-4422-88b4-5ab4e91bf75a)

### **TL;DR**

The exploration of bypassing extension blacklists to upload web shells, demonstrated in the PortSwigger Web Security Academy's lab, is a stark reminder of the game between cyber attackers and defenders. It not only showcases the attackers' ingenuity in finding loopholes but also highlights the indispensable need for robust, layered security defenses in web applications. Through this exercise, the critical role of stringent file validation, preference for whitelisting, and continuous security auditing is brought to the forefront, emphasizing that security is an ongoing process that requires constant vigilance and adaptation.

This practical scenario serves as a crucial lesson for both offensive and defensive cybersecurity professionals, illustrating the importance of understanding potential vulnerabilities and the necessity of developing proactive, comprehensive strategies to mitigate them. As the cyber landscape evolves, so must our approaches to securing web applications, underscoring the need for continuous learning, improvement, and a commitment to implementing dynamic and resilient security measures.
