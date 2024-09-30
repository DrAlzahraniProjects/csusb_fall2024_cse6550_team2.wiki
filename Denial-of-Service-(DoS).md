## Introduction
* Denial of Service (DoS) is an attempt to attack a computer system, network, or service (like a chatbot) unavailable to users by sending too many requests which slows it down or completely stopping user access.
* General types of DoS attacks are
     * Flooding Attacks: Sending an overwhelming number of requests to the system to exhaust resources.
     * Application-Layer Attacks: Targeting the software or application (like a chatbot) by exploiting specific weaknesses in how it processes requests.
     * Distributed Denial of Service (DDoS): Similar to a DoS attack, but carried out from multiple machines or networks.
* Flooding Attack is the most common threat that would be expected to happen for this chatbot project.
# DoS Protection Policy
* To protect the chatbot against DoS attacks, we are implementing the following measures
     * Rate Limiting
       * A user will be restricted to 10 questions per minute. If the limit is exceeded, the user will receive the following message
       * Error Message

       ```bash
          "You’ve reached the limit of 10 questions per minute because the server has limited resources. Please try again in 3 minutes."
```
## Installation and Configuration for DoS Simulation
* Tools
     * Apache JMeter
     * Hping3
     * Python-based HTTP request flood






