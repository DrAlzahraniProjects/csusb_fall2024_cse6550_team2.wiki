1. [Installation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team2/wiki/Streamlit#installation)
2. [Configuration](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team2/wiki/Streamlit#configuration)
3. [Implementation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team2/wiki/Streamlit#implementation)
4. [Usage](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team2/wiki/Streamlit#usage)
5. [Troubleshooting](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team2/wiki/Streamlit#troubleshooting)


# Installation
inside the [Dockerfile](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team2/wiki/Docker-configuration) you need to install Streamlit and its dependency:
## 1. Add python packages and requirements: 
```
# Copy requirements.txt into the container
COPY requirements.txt /app/requirements.txt

# Install Python packages from requirements.txt
RUN mamba install --yes --file /app/requirements.txt && \
    mamba clean --all -f -y
```

## 2. Streamlit server: to run on the server we need to use this code
```
ENV STREAMLIT_SERVER_BASEURLPATH=/team2
ENV STREAMLIT_SERVER_PORT=5002
```
## 3. Runs Streamlit application 
put this code int the CMD* of the Dockerfile. this is to run the application(Docker Desktop needs to be open on windows). 
```
streamlit run app.py --server.port=5002
```
once it is running from the commands from the README.MD, you can access the application at: http://localhost:82/team2 or http://127.0.0.1:5002/ or http://localhost:5002/


# Configuration
## CSS
with this code in the app.py we can include the css file to style the website
``` 
with open("assets/style.css") as f:
    st.markdown(f'<style>{f.read()}</style>', unsafe_allow_html=True)
```


# Implementation
## 1. Import
to import Streamlit into the app.py we use 
```
import Streamlit as st
import time

```
this give us access to used Streamlit's library and we are able to use its widgets. Time gives lets us use delays and keep track of the time.

## 2. Widgets
Here are a couple of widgets that we used
### 1. Session States
allows persistent variable storage across reruns, with callbacks enabling dynamic state manipulation. we used this for keeping track of Conversation between the AI and user as well as the Statistics
here is an example of how to use session states.
```
user_input = st.session_state['user_input']
```
### 2. Markdown
used to display text. We are also able to style it with CSS and Html
```
st.markdown(body, unsafe_allow_html=False, *, help=None)
```
### 3. Text input
for the feature where the user is able to input there own text and send it we use `st.text_input`. We are then able to grab that message and pass it thorough the `process_input()` function

### 4. Side bar 
`st.sidebar` lets open a bar on the left side where we can put information. `st.sidebar.tile` for displaying a tile on the side bar . for our case we called it "Metric Summery". `st.sidebar.expander` to create small dropdown

### 5. set_page_config
we used this to set a custom tab title insted of app.py
```
st.set_page_config(page_title = "Academic Chatbot - Team2")#keep on top for tab title
```
![image](https://github.com/user-attachments/assets/3e7a08d3-bc86-4eea-afa2-77e9ad05c898)

# Usage

# Troubleshooting