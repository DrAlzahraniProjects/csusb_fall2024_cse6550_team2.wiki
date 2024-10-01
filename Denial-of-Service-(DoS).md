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
   To mitigate a DoS attack, you can implement rate limiting, blocking malicious IPs, and scaling infrastructure. Below are code examples for each mitigation strategy, focusing on web servers (e.g., Nginx, AWS, and Linux firewalls)
* Rate Limiting Implementation
  Below is the implementation for rate limiting using Flask and Flask-Limiter to prevent DoS attacks
```python
   from flask import Flask, request, jsonify
   from flask_limiter import Limiter
   from flask_limiter.util import get_remote_address

   app = Flask(__name__)

   # Initialize rate limiting (limits users to 10 requests per minute)
   limiter = Limiter(app,
        key_func=get_remote_address,  # Limits requests based on client IP
        default_limits=["10 per minute"]
   )  

   @app.route("/chat", methods=["POST"])
   @limiter.limit("10 per minute")  # Restrict each user to 10 requests per minute
   def chatbot():
        user_message = request.json.get("message")
        response = generate_chatbot_response(user_message)  # Chatbot logic
        return jsonify({"response": response})

    if __name__ == "__main__":
        app.run(host="0.0.0.0", port=5002)
```
* Deploy Web Application Firewall (WAF)
  It can filter and block malicious traffic before it reaches your chatbot
  Reload Nginx Configuration
  1. Block a Specific IP Address
```bash
   sudo iptables -A INPUT -s <malicious_ip> -j DROP
```
  2. Save the IPTables Rules:
```bash
   sudo iptables-save > /etc/iptables/rules.v4
```
Replace ```<malicious_ip> ```with the actual IP address you want to block.
Option 2: Blocking IPs with Nginx
Nginx can also block specific IPs by adding the following to your server configuration:
```python
   server {
    listen 80;
    server_name your-chatbot-url.com;

    # Block malicious IPs
    deny 192.168.1.100;  # Example IP

    location /api/chat {
        proxy_pass http://backend_chatbot_server;
    }
}
```
After modifying the Nginx configuration, reload it:
```bash
   sudo nginx -s reload
```
Auto-Scaling Infrastructure (AWS Example)
If your chatbot is deployed on AWS (e.g., EC2 instances), you can use AWS Auto Scaling to handle increased traffic during a DoS attack by automatically adding more instances when needed.

Step 1: Set Up Auto Scaling on AWS
Create an EC2 Auto Scaling Group:

Open the EC2 Auto Scaling console in AWS.
Create a Launch Template or Launch Configuration for your chatbot server (ensure the necessary configurations like security groups and IAM roles are set).
Create an Auto Scaling Group using this launch configuration or template.
Set Scaling Policies:

Configure a scaling policy that adds instances when CPU utilization exceeds a certain threshold (e.g., 80%).
Example AWS CLI command to create a scaling policy:
```bash
aws autoscaling put-scaling-policy \
    --auto-scaling-group-name chatbot-asg \
    --policy-name scale-out \
    --scaling-adjustment 2 \
    --adjustment-type ChangeInCapacity
```
CloudWatch Alarm for Auto Scaling:

Set up CloudWatch alarms that monitor CPU usage and trigger the scaling policies.
Example AWS CLI command to create a CloudWatch alarm
```bash
   aws cloudwatch put-metric-alarm \
    --alarm-name high-cpu-alarm \
    --metric-name CPUUtilization \
    --namespace AWS/EC2 \
    --statistic Average \
    --period 300 \
    --threshold 80 \
    --comparison-operator GreaterThanThreshold \
    --evaluation-periods 2 \
    --alarm-actions arn:aws:autoscaling:us-west-2:123456789012:scalingPolicy:your-policy-id:autoScalingGroupName/chatbot-asg:policyName/scale-out
```
Auto-Scaling Down
* Create a separate scaling policy to reduce the number of instances when CPU utilization drops below a threshold (e.g., 40%).



