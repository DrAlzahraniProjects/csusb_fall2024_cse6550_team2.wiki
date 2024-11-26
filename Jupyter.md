1. [Installation](#Installation-steps)<br/>
2. [Configuration](#Configuration)<br/>
3. [Implementation](#Implemantation)<br/>
4. [Usage](#Usage)<br/>
5. [Troubleshooting](#Troubleshooting)<br/>
 
## Installation

### Prerequisites
* Make sure Python is version 3.7 or later by using this comand 
``` 
python --version
 ```
* Make sure that pip is up to date using this command
```
python -m pip install --upgrade pip
```

### 1. Add Jupyter as a requirement in requirement.txt so it installs along with the other required Python packages

![requirement.txt screenshot](https://github.com/user-attachments/assets/cb5b819e-d6b5-4983-94ce-63e74ec91146)

Image 1: Jupyter added to requirements.txt



### 2. Check if Docker is installed 

Before adding jupyter to the docker, make sure docker is installed by using the following command in the terminal:


```    
docker --version
 ```

If it is not installed, you should go to the [Docker](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team2/wiki/Docker) wiki page and follow the instillation steps

### 3. Copy requirement to docker 



![copy requirement screenshot](https://github.com/user-attachments/assets/1849525a-9abf-4b9a-8322-d97e8aaaf305)

Image 2: Copy requirements.txt to Docker

This should copy the `requirements.txt` into `/app/requirements.txt`, from where the required packages will be downloaded

### 4. Install Jupyter notebook

  Make sure that the python version is at least 3.6 and you can go [here](https://pip.pypa.io/en/stable/installation/) to make sure its up to date. When on the required version you can use the following command in the terminal to install jupyter

```
    pip install jupyter 
```

  When it is installed, we can use the lines in the image below to install Jupyter directly into the Dockerfile

![Install Jupyter notebook screenshot](https://github.com/user-attachments/assets/b6f89ac0-7c0a-444e-a183-a4643b7f4dc8)


Image 3: Install Jupyter notebook

### 5. Check if jupyter is installed

  Type the following command into the terminal to make sure that it's properly installed

```
    jupyter --version
```


### 6. Open Jypyter notebook

  Using this url we are able to open the [notebook](https://bit.ly/4g5dy7Z)

## Configuration
 ### 1. Use this command in the terminal to configure the notebook
```
    jupyter notebook --generate-config
```
### 2.  The image below shows how the notebook’s configuration is set by creating a directory with all the configuration

![Jupyter notebook configuration screenshot](https://github.com/user-attachments/assets/8572650e-4567-4baf-9be3-4c1489cd3967)


Image 4: Configure notebook

###3. You should be able to access the notebook by using this command in the terminal

```
    jupyter notebook
```

Or you can go to this [url](https://bit.ly/4g5dy7Z)

The note book should look like the image below

![screenshot of Jupyter Notebook](https://github.com/user-attachments/assets/57bceaab-b605-40c4-90b5-e2f74adbc96e)

Image 5: Jupyter Notebook



## Implementation

 This makes sure that jupyter is implemented

![Jupyter notebook implementation screenshot](https://github.com/user-attachments/assets/d63837e9-0627-4bd2-bb68-60d427a3bedb)


Image 6: Jupyter notebook implementation

Use the flowing command to open Jupyter notebook with docker on port 6002. This allows you to open the notebook through [localhost](http://localhost:6002) 
```
docker run -p 6002:6002 team2-app
```


## Usage

The command below allows us to run jupyter notebook on port 6002 through the docker

![Jupyter Notebook port screenshot](https://github.com/user-attachments/assets/f265bd37-8bb3-43f8-af3c-68b43c79a6b1)


Image 7: Change jupyter port

Using Markdown and Python, we can create the following

![juputer notebook example screenshot](https://github.com/user-attachments/assets/74d20a37-0644-4984-bab3-151f9b1a25e4)



Image 8: Juputer notebook example

by writing the text in image 9 into mark down

![markdown code screenshot](https://github.com/user-attachments/assets/67e8fdfd-c944-419f-bb5d-d97a0c58f32a)



Image 9: Markdown text

 Markdown allows us to write well-formatted notes using this format
```
    # for titles
    ## for major headings
    ### for subheadings
    - for bullet points

```

 Jupyter allows us to use python normally alongside the markdowns so we can describe every segment of code in detail

![python in Jupyter notebook screenshot](https://github.com/user-attachments/assets/93a9d749-2ed0-403f-affd-25046e4c1baf)


Image 10: Python in jupyter notebook

Using the steps above we documented our code into jupyter notebook
![Final Jupyter notebook ](https://github.com/user-attachments/assets/58114cbb-b054-40bb-b65a-68fea12cdd62)

Image 11: Jupyter Notebook with Markdown, Python code cell, and the output of the code cell

You can see the full jupyter notebook [here](https://bit.ly/4g5dy7Z)


## Troubleshooting

### 1. Jupyter notebook not opening 
If you are unable to open Jupyter Notebook in the browser, make sure that port 6002 is properly mapped to Docker. You can also use this command to check for port conflicts

```
    docker run -p 82:82 -p 5002:5002 -p 6002:6002 team2-app
```
### 2. Increase Docker Resources

Increase Docker container resource limits to ensure sufficient resources are allocated by using the command below


```
    docker run -m 4g --cpus="2" -p 6002:6002 your_image_name
```
### 3. Other Errors 
If there are any errors installing packages, make sure the `requirement.txt` file is correctly specified and check the version specified is comparable to avoid dependency conflicts

### 4. Debugging Tip
Used to check Jupyter logs
```
jupyter notebook --debug
```

