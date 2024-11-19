1. [Installation steps](#Installation-steps)<br/>
2. [Configuration](#Configuration)<br/>
3. [Implementation](#Implemantation)<br/>
4. [Usage](#Usage)<br/>
5. [Troubleshooting](#Troubleshooting)<br/>
 
## Installation steps
1. Add jupyter as a requirement in requirement.txt

![WhatsApp Image 2024-10-05 at 13 15 21_7d825322](https://github.com/user-attachments/assets/da05162c-eb94-47d6-8b07-ec8b323ab31b)

2. Copy requirement to docker 

![WhatsApp Image 2024-10-05 at 13 16 23_bdd7d7a2](https://github.com/user-attachments/assets/f5d215c9-fc93-49d9-864f-3a0b8b1d626e)

3. Install Jupyter notebook

  Using the lines in the image below, we are able to install Jupyter notebook directly into the Dockerfile

![WhatsApp Image 2024-10-05 at 13 16 02_4bee5c57](https://github.com/user-attachments/assets/bad02305-6f57-4251-b887-2e0cf9dcce9d)

4. Check if its installed

  Type the folowing command into the terminal to make sure that its properly installed
##
    jupyter --version
5. Open Jypyter notebook

  Using this url we are able to open the notebook: http://localhost:6002/team2/jupyter

## Configuration
* You can configure the notebook by using this command in the terminal
##
    jupyter notebook --generate-config
##
* Jupyter is configures the port and other settings
* The image below shows how the notebooks configuration are set by creating a directory with all the configuration.

![image](https://github.com/user-attachments/assets/18c69976-150b-4067-8a62-08bf081b49c1)

* You should be able to access the note book by using this command in the terminal

##
    jupyter notebook
##

* Or you can go to this url:
http://localhost:6002/team2/jupyter

* The note book should look like the image below

![WhatsApp Image 2024-10-05 at 13 05 42_0fa1122c](https://github.com/user-attachments/assets/aa3c294d-7e44-4eb3-b00f-77c2d06ae3ca)



## Implementation

* This makes sure that jupyter is implemented

![WhatsApp Image 2024-10-05 at 13 12 16_822c81c2](https://github.com/user-attachments/assets/f382b7ae-9068-4436-8175-f4fa49e80f5d)


## Usage

* The command below allows us to run jupyter notebook on port 6002 through the docker

![WhatsApp Image 2024-10-05 at 13 11 36_3d524820](https://github.com/user-attachments/assets/b3377d44-28c2-4f4b-975b-1acb889f2670)

* Using markdown and python we are able to create this

![image](https://github.com/user-attachments/assets/0d5a2726-df25-49f9-b84d-929775bde2aa)

* by writing this in mark down

![image](https://github.com/user-attachments/assets/d1b66590-f075-4ab5-8fd8-58f7e1e06f25)


* Markdown allows us to write well formatted notes using this format
##
    # for titles
    ## for major headings
    ### for subheadings
    - for bullet points
##

* Jupyter allows us to use python normally alongside the markdowns so we can describe every segment of code in detail

![image](https://github.com/user-attachments/assets/a3e29b2c-edc6-42c5-a32f-280db01216f5)


## Troubleshooting
* Used to check for port conflicts 

##
    docker run -p 82:82 -p 5002:5002 -p 6002:6002 team2-app
##

* Increase Docker container resource limits to ensure the Docker environment has enough resources allocated.


##
    docker run -m 4g --cpus="2" -p 6002:6002 your_image_name
##