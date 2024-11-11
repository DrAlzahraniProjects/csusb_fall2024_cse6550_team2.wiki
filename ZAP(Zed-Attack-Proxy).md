ZAP, or "Zed Attack Proxy," is an open-source web application security scanner developed by the OWASP (Open Web Application Security Project). It helps security professionals and developers identify vulnerabilities in web applications by performing automated scans and providing tools for manual testing. ZAP is user-friendly and widely used for penetration testing and vulnerability assessment.

[Installation steps](#Installation-steps)<br/>
[Configuration](#Configuration)<br/>
[Implementation](#Implemantation)<br/>
[Usage](#Usage)<br/>
[Troubleshooting](#Troubleshooting)<br/>

## **Installation steps**
### 1.Download ZAP
 * Go to the [OWASP ZAP Downloads page ](https://www.zaproxy.org/download/)
 * Choose the appropriate installer for your operating system:
    * Windows: .exe
    * Mac: .dmg
    * Linux: .tar.gz
##
### 2.Install Zap
 * Windows
    * Run the installer and follow the prompts
 * Mac 
    * Open the downloaded .dmg file drag ZAP to the applications folder
 * Linux
    * Extract the downloaded file
##
       tar -xzf ZAP_2.x.x_Linux.tar.gz
##
   Navigate to the directory and run
##  
       ./zap.sh
##

### 3. Launch ZAP
 * Windows: Open ZAP from the start menu
 * Mac: Launch ZAP from applications
 * Linux: Run
##
    ./zap.sh
##

### 4.Configure Proxy
  * Set your browser to use ZAP as a proxy:
     * Host: localhost
     * Port: 8080

## **Configuration**
Proxy Interception: Fundamentally, ZAP serves as an intercepting proxy. In other words, ZAP intercepts and examines all HTTP/S communication while positioned in between the browser and the web application. If you set up ZAP as your browser's proxy, ZAP will track, examine, and even alter requests and answers in real time. Proxy Setup: “Configure ZAP to act as a proxy between your browser and the web application. In ZAP’s settings, assign 127.0.0.1 as the address and 8080 as the port. This intercepts web traffic for analysis.” SSL Configuration: Briefly cover SSL setup to enable secure traffic interception, especially useful for testing HTTPS sites
### Step 1: Set Up ZAP Proxy
* Open ZAP on your machine
![Screenshot 2024-10-06 222813](https://github.com/user-attachments/assets/91119275-4cf5-4e69-b405-8e686530df4d)
Fig 1: Home page of Zed Attack Proxy

Sections of the interface

* Sites Pane (Top Left): A tree structure of every website you visit is displayed here. ZAP will add the requested domains and URLs to this list as you navigate.
* History Pane (Bottom Left): Every request and response, including headers and contents, is logged in this window. For more investigation, you can examine each request separately.
* Request/Response Tabs (Right Panel): The headers, body, and parameters of a request are shown here when you choose it from the History window. It enables you to examine or alter the traffic.
*  Spider and Active Scan: We'll go into more depth later, but these programs automatically crawl and scan webpages for vulnerabilities.

 Click on the Tools menu and choose Options
![Screenshot 2024-10-06 222912](https://github.com/user-attachments/assets/0d345f16-023d-407c-a224-2515f1c2fd76)
Fig 2: Open Tools menu and choose Options
* Under the Local Proxy settings, ensure that the default proxy port is set (e.g., 8080). You can change this if needed
![Screenshot 2024-10-06 223154](https://github.com/user-attachments/assets/f2fcad92-4d47-41d9-8b33-ec6760655aab)
Fig 3: Options of ZAP tool
* Take note of the proxy IP (usually 127.0.0.1) and port
##
### Step 2: Configure Your Browser to Use ZAP as a Proxy
* Open chrome and go to settings
![Screenshot 2024-10-06 223635](https://github.com/user-attachments/assets/729f01a6-55d4-488f-b031-8f36016886e7)
* Check the system settings
![Screenshot 2024-10-06 223822](https://github.com/user-attachments/assets/80788cc5-11b8-416a-b2ef-ff37f4e8767c)
* Open the computer's proxy settings
![Screenshot 2024-10-06 223837](https://github.com/user-attachments/assets/51fd24d3-2281-442d-ae3e-7f2657213b57)
* Set the HTTP Proxy to 127.0.0.1 and the Port to 8080
![Screenshot 2024-10-06 224207](https://github.com/user-attachments/assets/6e1d365f-c3d1-4281-ae26-c3316b6b207c)
* Check the option to use this proxy for all protocols
* Click OK to apply the settings
##
### Step 3: Test the Proxy Setup
* In your browser, visit a simple website (e.g., http://testphp.vulnweb.com/)
![Screenshot 2024-10-06 224357](https://github.com/user-attachments/assets/4ad36040-4da6-48b5-a7a2-3c7abeb75e03)
* In ZAP, you should see the traffic captured in the Sites or History tab
![Screenshot 2024-10-06 224427](https://github.com/user-attachments/assets/f3081438-dcc4-4743-aa49-9e6b7b534080)

## **Implementation**
### Step 1: Scanning a Target Website
* Spider the website
   * In ZAP, enter the URL of the website you want to scan in the URL to Attack field at the top
     ![Screenshot 2024-10-06 224829](https://github.com/user-attachments/assets/5954ab44-eb0b-44bf-98e5-381e16656665)
   * ZAP will crawl the site and find all accessible pages
     ![Screenshot 2024-10-06 225132](https://github.com/user-attachments/assets/2d8bd7eb-cea9-49fe-b0bc-676839fcdee9)
   * On Spider bar we can see the following
     ![Screenshot 2024-10-06 225039](https://github.com/user-attachments/assets/88a53a57-de16-432c-9806-057ec0161cc0)
* Perform Active Scanning
   * After the spider has completed, click on the + symbol and select Active Scan
    ![Screenshot 2024-10-06 225359](https://github.com/user-attachments/assets/6e2b5db2-7a9f-498c-9aff-3f15b065d7e6)
   * ZAP will perform vulnerability tests on the website
    ![Screenshot 2024-10-06 225435](https://github.com/user-attachments/assets/b2cce54d-df3e-4a42-b7de-97cc011306bc)
* Review the Results
   * As ZAP scans, it will log any security issues in the Alerts tab.
   * You can view detailed information about each alert, including risk levels and possible exploitations
    ![Screenshot 2024-10-06 225732](https://github.com/user-attachments/assets/ea3c74bf-e9d5-412e-8431-5cb675422dcd)

### Step 2: Saving and Analyzing Reports
* Generate a report:
   * After scanning, go to Reports > Generate Report
   * Choose the format (HTML, XML) and location to save the file
    ![Screenshot 2024-10-06 225805](https://github.com/user-attachments/assets/c66b2d75-9480-4e00-ab78-1e824e2f5ed9)
* Review Alerts
   * ZAP will categorize the vulnerabilities found (e.g., XSS, SQL Injection) under the Alerts tab. Each alert has detailed descriptions and recommended fixes

---

## **Usage**

### **1. Scanning a Target Website**
- **Spider the Website**: Enter the URL of the website you want to scan in the "URL to Attack" field. ZAP will crawl the site to find all accessible pages.
- **Perform Active Scanning**: After the spider completes, click the "+" symbol and select "Active Scan" to perform vulnerability tests.

### **2. Review the Results**
- Alerts tab: ZAP logs any security issues detected during the scan. You can view detailed information about each alert, including risk levels and potential exploitations.

### **3. Saving and Analyzing Reports**
- Generate a report by navigating to **Reports > Generate Report**. Choose the desired format (HTML, XML) and location to save the file.
- Review alerts categorized under the Alerts tab for vulnerabilities such as XSS or SQL Injection, each with detailed descriptions and recommended fixes.

---

## Troubleshooting
### Step 1: Check Windows Firewall Settings
* If ZAP can’t bind to a port or access certain resources, ensure that Windows Firewall isn’t blocking it. Allow ZAP through the firewall if necessary
![Screenshot 2024-10-06 230252](https://github.com/user-attachments/assets/4ed70c50-7107-415f-895f-666e9c0a2f36)

### Step 2: Permission Issues
* Ensure that ZAP has the necessary permissions on your computer to intercept traffic, especially if testing local websites
![Screenshot 2024-10-06 230313](https://github.com/user-attachments/assets/23f03840-27d3-41c9-8e05-766c800306fd)

## Resources 
### Step 1: ZAP User Guide 
* The official documentation provides detailed explanations on ZAP’s features, configuration, and usage: ZAP User Guide [ZAP User Guide](https://www.zaproxy.org/docs/desktop/)
### Step 2: API Documentation
* ZAP has a powerful REST API for automation and integration: ZAP API Documentation[ ZAP API Documentation](https://www.zaproxy.org/docs/api/#introduction)
### Step 3: Tutorials and Getting Started Guides
* OWASP ZAP Quick Start Guide: A beginner's guide to setting up ZAP and scanning for vulnerabilities [OWASP ZAP Quick Start Guide](https://www.zaproxy.org/docs/desktop/addons/quick-start/)
### Step 4: ZAP Add-ons Marketplace
* ZAP has a built-in marketplace for add-ons to extend functionality, accessible from the ZAP UI under Manage Add-ons