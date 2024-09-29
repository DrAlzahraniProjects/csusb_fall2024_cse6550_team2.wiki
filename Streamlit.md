1. [Installation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team2/wiki/Streamlit#installation)
2. [Configuration](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team2/wiki/Streamlit#configuration)
3. [Implementation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team2/wiki/Streamlit#implementation)
4. [Usage](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team2/wiki/Streamlit#usage)
5. [Troubleshooting](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team2/wiki/Streamlit#troubleshooting)


# Installation
inside the [Dockerfile](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team2/wiki/Docker-configuration) you need to install streamlit and its dependency:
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
## 1. CSS
change the style and look of the Strealit website by using
``` 
st.markdown(f"""
        ///css and HTML code go her
    """, unsafe_allow_html=True)
```
for example we this to style the rating buttons
``` 
st.markdown(f"""
        <div class="rating-buttons">
            <span class="rating-icon" title="Like">👍</span>
            <span class="rating-icon" title="Dislike">👎</span>
        </div>
    """, unsafe_allow_html=True)
```
# Implementation
## 1. Import
to import Streamlit into the app.py we use 
```
import streamlit as st
```
this give us access to used Streamlits library and we are able to use its widgets.

## 2. Widgets
Here are a couple of widgets that we used
### 1. Session States
allows persistent variable storage across reruns, with callbacks enabling dynamic state manipulation. we used this for keeping track of Converstion between the AI and user as well as the Statistics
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

# Usage

# Troubleshooting