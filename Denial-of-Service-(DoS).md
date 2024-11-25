# ***Denial of Service (DoS) Protection***

Denial of Service (DoS) attacks overwhelm a target system with a flood of illegitimate requests, preventing legitimate users from accessing services. This guide provides an implementation plan for protecting applications from DoS attacks using *rate limiting*.


## *Table of Contents*
1. [Installation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3/wiki/DoS#1-installation)
2. [Configuration](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3/wiki/DoS#2-configuration)
3. [Implementation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3/wiki/DoS#3-implementation)
4. [Usage](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3/wiki/DoS#4-usage)
5. [Troubleshooting](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3/wiki/DoS#5-troubleshooting)

---

## *1. Installation*

For this app we are using StreamLit via Docker to implement rate limiting for preventing DoS attack, so follow these steps to verify that you have a proper Docker installation.

## Step 1. Ensure Docker is Installed
Docker is the backbone of our containerized workflow. It enables you to package your application and its dependencies into a portable container, ensuring consistency across development, testing, and production environments.


### Instructions:
1. Open your terminal and run the following command to verify if Docker is installed:
bash
docker --version



This command should return the installed Docker version, as shown in the screenshot below:

<img width="577" alt="Screenshot 2024-11-21 at 2 57 32 PM" src="https://github.com/user-attachments/assets/3ccf80e9-5f9a-4716-a741-2c72fc0609bc">

Figure 1: If Docker is already installed, it will show you the version like this. 

If Docker isn’t installed, proceed to the next step.

2. Download and install Docker Desktop from the official [Docker website](https://www.docker.com/). After downloading, follow the installation instructions specific to your operating system (Windows, macOS, or Linux). Once installed, you should be able to verify the version again using the previous command.

3. After installation, verify Docker is working by running:

bash
docker run hello-world



This command pulls and runs a test image to confirm your Docker setup is functional.
<img width="723" alt="Screenshot 2024-11-21 at 3 04 56 PM" src="https://github.com/user-attachments/assets/34f560fb-6b59-4f09-aa63-3faae29ab023">

Figure 2: If Docker is installed properly, it will give you the message like this. 


## *2. Configuration*

### *Variables*

Configure the following environment variables in "streamlit.py" file for rate limiting:

bash
MAX_REQUESTS_PER_MINUTE =
BLOCK_DURATION_SECONDS =


<img width="795" alt="Screenshot 2024-11-23 at 6 44 45 PM" src="https://github.com/user-attachments/assets/2441d985-62fe-4f65-9927-8fbcac973bc8">

Figure 3: Variables used for setting up the maximum number of requests per user allowed per minute and block duration 


## *3. Implementation*

### *Step 1: Define Rate-Limiting Logic*

Add the 'check_rate_limit' function into the "streamlit.py" file to track request timestamps and enforce limits:

def check_rate_limit():
    """Check if the user has exceeded the rate limit."""
    now = time.time()
    if "request_timestamps" not in st.session_state:
        st.session_state.request_timestamps = []

    # Remove timestamps older than a minute
    st.session_state.request_timestamps = [
        t for t in st.session_state.request_timestamps if now - t <= 60
    ]

    # Check if the rate limit has been exceeded
    if len(st.session_state.request_timestamps) >= MAX_REQUESTS_PER_MINUTE:
        if "block_until" in st.session_state and st.session_state.block_until > now:
            st.error(
                "You’ve reached the limit of 10 questions per minute because the server has limited resources. Please try again in 3 minutes."
            )
            st.stop()
        else:
            st.session_state.block_until = now + BLOCK_DURATION_SECONDS
            st.error(
                "You’ve reached the limit of 10 questions per minute because the server has limited resources. Please try again in 3 minutes."
            )
            st.stop()

    # Add current timestamp to the list
    st.session_state.request_timestamps.append(now)


### Explanation:

*1. check_rate_limit Function:*
* Maintains a list of timestamps for user requests in st.session_state.
* Removes timestamps older than one minute to keep the list up-to-date.
* Checks if the number of timestamps exceeds the maximum allowed requests per minute.
* Implements a blocking mechanism that prevents further requests for three minutes after hitting the rate limit.


### *Step 2: Integrate with User Input Handling*

Call check_rate_limit in the handle_user_input function.

<img width="971" alt="Screenshot 2024-11-23 at 7 07 03 PM" src="https://github.com/user-attachments/assets/d8f336db-1938-4fdf-a6d7-04ac9e2d7a5a">

Figure 4: Calling the "check_rate_limit" function for each user input prompt

### Explanation:
* When a user sends a request, the check_rate_limit function is invoked to ensure they haven’t exceeded the allowed number of requests per minute.
* If they exceed the limit, an error message is shown, and further requests are blocked for three minutes.
* If the user is within the limit, their request is processed as usual

## *4. Usage*

## Step 1. Building the Docker Image
Once your Dockerfile is prepared, you can build the Docker image. This process packages your application and its dependencies into a single image.

### Instructions:

1. Run the following command to build the Docker image:
bash
docker build -t team3-app .


This command creates a Docker image named team3-app. The terminal will display the build process, and a successful build should output something similar to the screenshot below:

<img width="821" alt="Screenshot 2024-10-11 at 3 35 28 PM" src="https://github.com/user-attachments/assets/6895250e-57c6-4df8-ba5b-1630754340d8">

Figure 5: To view the build details you can access that URL

## Step 2. Running the Docker Container
After the Docker image is built, you can run the container using the following command:

bash
docker run --env-file .env -p 5003:5003 -v $(pwd):/app team3-app



This exposes the Streamlit app on port 5003 so you can now view your Streamlit app in your browser using the following URL:
bash
http://0.0.0.0:5003/team3



## Step 3. Simulate Requests

Use a browser to send multiple requests in a short span.

<img width="1512" alt="Screenshot 2024-11-23 at 9 40 00 PM" src="https://github.com/user-attachments/assets/1adc6abd-fea1-4a39-8140-ad0ed3070b32">

Figure 6: Send multiple requests in 1 minute

## Expected Behavior: 

The system will allow up to 10 requests per minute. Exceeding the limit will show an error message: “You’ve reached the limit of 10 questions per minute because the server has limited resources. Please try again in 3 minutes.”

<img width="1055" alt="Screenshot 2024-11-23 at 7 23 07 PM" src="https://github.com/user-attachments/assets/d42d40bc-d63d-495c-8a7d-44a125e97c6a">

Figure 7: It will give an error message and block the user for specified period of time

## *5. Troubleshooting*

### Common Issues:

*1. Rate Limit Not Enforced:*
> Cause: Session state not initialized

> Solution: Verify the initialization in streamlit.py

<img width="623" alt="Screenshot 2024-11-23 at 7 28 35 PM" src="https://github.com/user-attachments/assets/8303f4a0-00db-4111-94e1-64b995fba202">

Figure 8: Check if the session has been initialized or not

*2. Unexpected Blocking:*
> Cause: Clock skew or incorrect timestamps

> Solution: Use time.time() consistently and verify the server clock settings

*3. Docker Environment Issues:*
> Cause: Missing dependencies

> Solution: Rebuild the Docker image by the following command

bash
docker-compose build


## *Conclusion*

This project offers a DoS protection by rate limiting and logging. Properly configuring these tools can help secure your infrastructure against various forms of malicious activity.
