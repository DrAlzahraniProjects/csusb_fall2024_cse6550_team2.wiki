1. [Installation steps](#Installation-steps)<br/>
2. [Configuration](#Configuration)<br/>
3. [Implementation](#Implemantation)<br/>
4. [Usage](#Usage)<br/>
5. [Troubleshooting](#Troubleshooting)<br/>
 
## Installation steps
1. Add jupyter as a requirement in requirement.txt so jupyter will install with the other required python packages.

![requirement.txt screenshot](https://github.com/user-attachments/assets/cb5b819e-d6b5-4983-94ce-63e74ec91146)

Image 1: Add Jupyter added to requirements.txt



2. check if docker is installed 

Before adding jupyter to the docker, make sure docker is installed by using the following command in the terminal:

##
    docker --version

If its is not installed you should go to the [Docker](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team2/wiki/Docker) wiki page and follow the instillation steps.

3. Copy requirement to docker 



![copy requirement screenshot](https://github.com/user-attachments/assets/1849525a-9abf-4b9a-8322-d97e8aaaf305)

Image 2: copy requirement.txt to docker

This should copy the `requirements.txt` into `/app/requirements.txt` where the required packages will be downloaded from.

4. Install Jupyter notebook

  Make sure that the python version is at least 3.6 and you can go [here](https://pip.pypa.io/en/stable/installation/) to make sure its up to date. When on the required version you can use the following command in the terminal to install jupyter

##
    pip install jupyter 

  When it is installed we can use the lines in the image below to install jupyter directly into the Dockerfile

![Install Jupyter notebook screenshot](https://github.com/user-attachments/assets/b6f89ac0-7c0a-444e-a183-a4643b7f4dc8)


Image 3: Install Jupyter notebook

5. Check if its installed

  Type the following command into the terminal to make sure that its properly installed
##
    jupyter --version
6. Open Jypyter notebook

  Using this url we are able to open the [notebook](https://sec.cse.csusb.edu/team2/jupyter/tree?)

## Configuration
* You can configure the notebook by using this command in the terminal
##
    jupyter notebook --generate-config
##
* The image below shows how the notebooks configuration are set by creating a directory with all the configuration.

![Jupyter notebook configuration screenshot](https://github.com/user-attachments/assets/8572650e-4567-4baf-9be3-4c1489cd3967)


Image 4: Configure notebook

* You should be able to access the note book by using this command in the terminal

##
    jupyter notebook
##

* Or you can go to this [url](https://sec.cse.csusb.edu/team2/jupyter/tree?)

* The note book should look like the image below

![screenshot of Jupyter Notebook](https://github.com/user-attachments/assets/57bceaab-b605-40c4-90b5-e2f74adbc96e)

Image 5: Jupyter Notebook



## Implementation

* This makes sure that jupyter is implemented

![Jupyter notebook implementation screenshot](https://github.com/user-attachments/assets/d63837e9-0627-4bd2-bb68-60d427a3bedb)


Image 6: Jupyter notebook implementation


## Usage

* The command below allows us to run jupyter notebook on port 6002 through the docker

![Jupyter Notebook port screenshot](https://github.com/user-attachments/assets/f265bd37-8bb3-43f8-af3c-68b43c79a6b1)


Image 7: Change jupyter port

* Using markdown and python we are able to create this

![juputer notebook example screenshot](https://github.com/user-attachments/assets/74d20a37-0644-4984-bab3-151f9b1a25e4)



Image 8: Juputer notebook example

* by writing this in mark down

![markdown code screenshot](https://github.com/user-attachments/assets/67e8fdfd-c944-419f-bb5d-d97a0c58f32a)



Image 9: Markdown text

* Markdown allows us to write well formatted notes using this format
##
    # for titles
    ## for major headings
    ### for subheadings
    - for bullet points
##

* Jupyter allows us to use python normally alongside the markdowns so we can describe every segment of code in detail

![python in Jupyter notebook screenshot](https://github.com/user-attachments/assets/93a9d749-2ed0-403f-affd-25046e4c1baf)


Image 10: Python in jupyter notebook

Using the steps above we documented our code into jupyter notebook
![Final Jupyter notebook ](https://github.com/user-attachments/assets/58114cbb-b054-40bb-b65a-68fea12cdd62)

Image 11: Jupyter notebook with markdown, python code cell, and the output of the code cell

You can see the full jupyter notebook [here](https://sec.cse.csusb.edu/team2/jupyter/notebooks/Academic_Chatbot.ipynb)


## Troubleshooting

If you are unable to open the jupyter in the browser, make sure that port 6002 is properly mapped to the docker. You can also used this command to check for port conflicts.

##
    docker run -p 82:82 -p 5002:5002 -p 6002:6002 team2-app
##

* Increase Docker container resource limits to ensure the Docker environment has enough resources allocated.


##
    docker run -m 4g --cpus="2" -p 6002:6002 your_image_name
##

If there are any errors installing packages, make sure the `requirement.txt` file is correctly specified and check the version specified is comparable to avoid dependency conflicts.