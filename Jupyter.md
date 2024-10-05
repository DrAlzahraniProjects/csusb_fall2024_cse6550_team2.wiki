1. [Installation steps](#Installation-steps)<br/>
2. [Configuration](#Configuration)<br/>
3. [Implementation](#Implemantation)<br/>
4. [Usage](#Usage)<br/>
5. [Troubleshooting](#Troubleshooting)<br/>
 
## Installation steps
1. Add jupyter as a requirement in requirement text

![WhatsApp Image 2024-10-05 at 13 15 21_7d825322](https://github.com/user-attachments/assets/da05162c-eb94-47d6-8b07-ec8b323ab31b)

2. Copy requirement to docker

![WhatsApp Image 2024-10-05 at 13 16 23_bdd7d7a2](https://github.com/user-attachments/assets/f5d215c9-fc93-49d9-864f-3a0b8b1d626e)

3. Install Jupyter:
##
    pip install jupyter

  or you can put it directly into the docker file

![image](https://github.com/user-attachments/assets/5cec705f-32c5-4f47-9f82-ad27fd50b792)

4. Check if its installed:
##
    jupyter --version
5. Open Jypyter:
##
    jupyter notebook

## Configuration
* You can configure using the notebook using:
##
    jupyter notebook --generate-config
##
* Jupyter is configures the port and other setings:

![image](https://github.com/user-attachments/assets/18c69976-150b-4067-8a62-08bf081b49c1)

* You should be able to access the note book by using: 

##
    jupyter notebook
##

* the command should open the notebook

![WhatsApp Image 2024-10-05 at 13 05 42_0fa1122c](https://github.com/user-attachments/assets/aa3c294d-7e44-4eb3-b00f-77c2d06ae3ca)



## Implementation

* This makes sure that jupyter is implemented

![WhatsApp Image 2024-10-05 at 13 12 16_822c81c2](https://github.com/user-attachments/assets/f382b7ae-9068-4436-8175-f4fa49e80f5d)


## Usage
* Using markdown and python we are able to create this

![image](https://github.com/user-attachments/assets/0d5a2726-df25-49f9-b84d-929775bde2aa)

* Markdown allows us to write well formatted notes using:
##
    # for titles
    ## for major headings
    ### for subheadings
    - for bullet points
##

* Jupyter allows us to put python normally alongside the markdowns:
##
   print("Hello, World - Team 2!")
##

## Troubleshooting