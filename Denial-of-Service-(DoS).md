## Introduction
* Denial of Service (DoS) is an attempt to attack a computer system, network, or service (like a chatbot) unavailable to users by sending too many requests which slows it down or completely stopping user access.
* General types of DoS attacks are
     * Flooding Attacks: Sending an overwhelming number of requests to the system to exhaust resources.
     * Application-Layer Attacks: Targeting the software or application (like a chatbot) by exploiting specific weaknesses in how it processes requests.
     * Distributed Denial of Service (DDoS): Similar to a DoS attack, but carried out from multiple machines or networks.
* Flooding Attack is the most common threat that would be expected to happen for this chatbot project.
## DoS Protection Policy
* To protect the chatbot against DoS attacks, we are implementing the following measures
     * Rate Limiting
       * A user will be restricted to 10 questions per minute. If the limit is exceeded, the user will receive the following message
       * Error Message
         ``` "You’ve reached the limit of 10 questions per minute because the server has limited resources. Please try again in 3 minutes." ```
     * Connection Throttling
       * Connections that exceed the allowed number of requests within a short period will be automatically closed by the server
     * Bot Detection
       * Basic bot detection will be implemented to recognize and block automated systems trying to flood the chatbot with requests
     * Logging and Monitoring
       * Logs of all requests will be stored, and traffic monitoring tools will be used to detect anomalies or potential DoS attacks   
## Implementation and Configuration
* This requires a combination of techniques at different layers of the network and application stack. Here are common prevention methods, along with examples of installation, configuration, and code for setup
    1. Rate Limiting
       * Rate limiting restricts the number of requests a user or IP can make to a service within a certain period. This helps prevent overwhelming a system with traffic
       * Step-by-step Setup
         * Download and installation
           * Download the latest stable version of Nginx from the official website: ```Nginx Windows Download```
           * Extract the downloaded ```.zip file``` to a directory on your system ```(e.g., C:\nginx)```.
         * Start Nginx
           - Open Command Prompt as Administrator, navigate to the folder where Nginx is installed, and run the following command to start Nginx

             ```bash
                cd C:\nginx
                start nginx
             ```
         * Create a Custom Error Page
           * Create a custom error page that will be shown to users when they exceed the request limit
             - Navigate to the Nginx HTML directory ```(C:\nginx\html by default)``` and create an HTML file named ```custom_503.html```

               ```bash
                  notepad C:\nginx\html\custom_503.html
               ```
            * Add the following content to the file
           
              ```html
                <!DOCTYPE html>
                <html lang="en">
                <head>
                    <meta charset="UTF-8">
                    <meta name="viewport" content="width=device-width, initial-scale=1.0">
                    <title>Rate Limit Exceeded</title>
                    <style>
                       body {
                         display: flex;
                         justify-content: center;
                         align-items: center;
                         height: 100vh;
                         font-family: Arial, sans-serif;
                       }
                       h1 {
                          font-size: 24px;
                          color: red;
                     }
                    </style>
                 </head>
                 <body>
                    <h1>You’ve reached the limit of 10 questions per minute because the server has limited resources. Please try again in 3 minutes.</h1>
                 </body>
                 </html>

         * Test if Nginx is Running
           * Open a web browser and navigate to ```http://localhost```. You should see the Nginx welcome page
         - Install Nginx if it's not already installed

           ```bash
           sudo apt update
           sudo apt install nginx
           ```
         - Configure rate limiting in the Nginx configuration file:

           ```bash
           sudo nano /etc/nginx/nginx.conf
           ```
         - Add the Rate Limiting Configuration
          
           ```nginx
              http {
                  limit_req_zone $binary_remote_addr zone=one:10m rate=10r/m;  # Limit to 10 requests per minute
               server {
                   listen 80;  # Adjust port as necessary
                   server_name your_domain.com;  # Replace with your domain
                   location / {
                       limit_req zone=one burst=20 nodelay;  # Allow bursts of up to 20
                       proxy_pass http://backend;  # Adjust backend server as needed
                       error_page 503 /custom_503.html;  # Custom error page
                              }
                        }
                    }
         
          - Create a custom HTML file that will display the error message

            ```bash
               sudo nano /usr/share/nginx/html/custom_503.html
            ```
          

   

