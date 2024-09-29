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

# Usage

# Troubleshooting