
1. [Installation](#installation)<br/>
2. [Configuration](#configuration)<br/>
3. [Implementation](#implementation)<br/>
4. [Usage](#usage)<br/>
5. [Troubleshooting](#troubleshooting)<br/>



## 1. Installation
To install Burp Suite Community Edition, follow these steps:

### Download

Visit the [Burp Suite Downloads page](https://portswigger.net/burp/communitydownload).
Choose the appropriate version for your operating system (Windows, macOS, or Linux).

### Installation Steps
#### For Windows:

1. Download the installer.
2. Run the installer and follow the on-screen prompts.
3. Launch Burp Suite from the Start menu.


## 2. Configuration

After installation, you need to configure Burp Suite to effectively use its features. The process varies depending on the browser you’re using; in this example, I’ll use Firefox. However, you can refer to the Burp Suite documentation [here](https://portswigger.net/burp/documentation/desktop/external-browser-config) on how to configure other browsers.

* Launch Burp Suite.

![burp1](https://github.com/user-attachments/assets/b09af167-db1a-4de5-9f3e-176aa0a4b3da)


* Select "Use Burp Defaults" and click "Start Burp" to access the main dashboard with tabs

![burp2](https://github.com/user-attachments/assets/5e21f410-2e29-4e0f-b978-225607d78710)


* Go to the "Proxy" tab.

![burp3](https://github.com/user-attachments/assets/25df9202-07de-4d88-9162-88c6f243d246)

* Ensure the proxy listener is enabled on the default port (usually 8080) in "Proxy settings".

![burp4](https://github.com/user-attachments/assets/00a104e7-3b44-449e-8642-9bfc4e479b6e)

* Configure your browser to use Burp as a proxy: For firefox, go to browser's network settings, set the HTTP proxy to 127.0.0.1 and port 8080.

![burp6](https://github.com/user-attachments/assets/991d712d-f811-4244-b114-25e0d2a15e80)

### SSL Certificate Installation

To intercept HTTPS traffic, you need to install the Burp SSL certificate: bash

* Open your browser and navigate to http://burpsuite/.

![Screenshot 2024-10-14 at 00-45-21 Burp Suite Community Edition](https://github.com/user-attachments/assets/ad2663df-cbf1-4027-b920-c79ac2a3f415)

* Follow the prompts to download and install the Burp CA certificate.

![burp7](https://github.com/user-attachments/assets/9f219ec7-1d51-4d83-914b-17f2a83ae5dc)

* Search for certificate in the search tab.

![burp8](https://github.com/user-attachments/assets/304ef1cf-ff0a-4d39-8ed2-0f951bbe7b41)

* Move to the Authorities tab, click Import.

![burp9](https://github.com/user-attachments/assets/f084b0cf-cc5a-4787-b526-cdd527a3f589)


## 3. Implementation

Burp Suite provides various features for web application testing. Here are some essential functionalities:

### Intercepting Requests

* Intercepting requests in Burp Suite allows you to examine, modify, and replay HTTP(s) traffic between your computer and the target web application. This is a fundamental feature for web application security testing. Ensure the Proxy is active and your browser is configured and intercept on.

![burp5](https://github.com/user-attachments/assets/d27637e1-a5e9-4b0a-9fa0-2bbfe386763d)

* Use the browser to navigate to a web application.

![burp10](https://github.com/user-attachments/assets/6173f13c-2288-4ddc-9041-cc6d6f2fd89e)

* Burp will intercept the requests, allowing you to analyze and modify them before they reach the server. In the Proxy tab, click "Forward" to pass through requests, and use "HTTP history" to monitor all HTTP traffic.

![burp11](https://github.com/user-attachments/assets/c800c546-fbd6-46ec-84cf-5b3995e76e40)

* Click Forward to allow the requests to pass through while monitoring the traffic and select http history option

![burp12](https://github.com/user-attachments/assets/50d3badc-5c43-471c-90f0-cc5e85ce9669)


##  4. Usage

### Using Repeater for testing websocket vulnerabilities

* Selected WebSocket request to test for vulnerabilities in a WebSocket request, send this to repeater and view the request in the repeater tab.

![burp13](https://github.com/user-attachments/assets/6d964806-2ddd-4a88-94cc-9d4226471f66)

* The request is attempting to upgrade the connection to a WebSocket. We focus on testing how the server responds to unexpected modifications in Host, Connection, Sec-WebSocket-Key, Sec-WebSocket-Version and Origin

![burp14](https://github.com/user-attachments/assets/4f3996f6-ca90-41d8-b38c-5c779668faff)

* In Repeater, modify headers.

    Origin Header: Changing this header helps test if the server restricts connections based on the origin, enhancing security against CSWSH. Click on 'Send' for any kind of modification or to get a response from server. Response from the server will be displayed at the right side

![burp16](https://github.com/user-attachments/assets/5e8a9e6f-9fb6-449c-9249-39a40e674dc8)

* Original request response.

![burp15](https://github.com/user-attachments/assets/018ae213-ac2c-499d-8617-e23e843470d9)

### Spidering a website 

![burp17](https://github.com/user-attachments/assets/1e0a5192-5c80-4428-bdee-11d9c32c46cf)

* Navigate to the Target tab.
* Right-click on the target site and select Spider this host.
* Burp will start crawling the website to discover additional endpoints.


## 5. Troubleshooting

1. Unable to Launch Burp Suite

    * Verify Java is installed.


2. Proxy Issues:
   
   *  Ensure your browser is correctly configured to route traffic through Burp Suite's proxy.

3. SSL/TLS Certificate Error

   *  If you encounter SSL/TLS certificate errors, ensure Burp Suite's certificate is installed in your browser. Go to Proxy > Options > Import / export CA Certificate, and follow the instructions for your browser.

4. High CPU Usage

   *  Reduce threads in Burp Suite settings: Go to Settings > Project Options > Connections > Reduce threads.


