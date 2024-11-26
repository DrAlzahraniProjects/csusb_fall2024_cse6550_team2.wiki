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

![requirement.txt screenshot](https://github.com/user-attachments/assets/eea747ee-fcd0-422b-a95e-152b6fa8c5e2)


_Image 1: Jupyter added to requirements.txt_ 



### 2. Check if Docker is installed 

Before adding jupyter to the docker, make sure docker is installed by using the following command in the terminal:


```    
docker --version
 ```

If it is not installed, you should go to the [Docker](https://bit.ly/4i3pqJj) wiki page and follow the instillation steps

### 3. Copy requirement to docker 



![copy requirement screenshot](https://github.com/user-attachments/assets/c1895afe-ae4b-4ecc-9f93-0c712714314e)


_Image 2: Copy requirements.txt to Docker_

This should copy the `requirements.txt` into `/app/requirements.txt`, from where the required packages will be downloaded

### 4. Install Jupyter notebook

  Make sure that the python version is at least 3.6 and you can go [here](https://bit.ly/3B2gkMf) to make sure its up to date. When on the required version you can use the following command in the terminal to install jupyter

```
    pip install jupyter 
```

  When it is installed, we can use the lines in the image below to install Jupyter directly into the Dockerfile

![Install Jupyter notebook screenshot](https://github.com/user-attachments/assets/524a694a-2921-4cb6-948c-d40461a600df)



_Image 3: Install Jupyter notebook_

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

![Jupyter notebook configuration screenshot](https://github.com/user-attachments/assets/8ae310be-85b8-4642-b6a7-77866f249965)



_Image 4: Configure notebook_

###3. You should be able to access the notebook by using this command in the terminal

```
    jupyter notebook
```

Or you can go to this [url](https://bit.ly/4g5dy7Z)

The note book should look like the image below

![screenshot of Jupyter Notebook](https://github.com/user-attachments/assets/c3417b92-7269-4610-a35a-99f82d6d7ca0)


_Image 5: Jupyter Notebook_



## Implementation

 This makes sure that jupyter is implemented

![Jupyter notebook implementation screenshot](https://github.com/user-attachments/assets/8a1c41fe-eb6d-4a18-b867-322531c587ea)



_Image 6: Jupyter notebook implementation_

Use the flowing command to open Jupyter notebook with docker on port 6002. This allows you to open the notebook through [localhost](http://localhost:6002) 
```
docker run -p 6002:6002 team2-app
```


## Usage

The command below allows us to run jupyter notebook on port 6002 through the docker

![Jupyter Notebook port screenshot](https://github.com/user-attachments/assets/f265bd37-8bb3-43f8-af3c-68b43c79a6b1)



_Image 7: Change jupyter port_

Using Markdown and Python, we can create the following

![juputer notebook example screenshot](https://github.com/user-attachments/assets/e26e57e0-2a02-4349-9607-2886dc103977)




_Image 8: Juputer notebook example_

by writing the text in image 9 into mark down

![markdown code screenshot](https://github.com/user-attachments/assets/67ac62c3-5cd0-47f9-b22b-c4b5b4776b5a)




_Image 9: Markdown text_

 Markdown allows us to write well-formatted notes using this format
```
    # for titles
    ## for major headings
    ### for subheadings
    - for bullet points

```

 Jupyter allows us to use python normally alongside the markdowns so we can describe every segment of code in detail

![python in Jupyter notebook screenshot](https://github.com/user-attachments/assets/e2e0544e-d9f8-4344-a2d7-48006b57173c)


_Image 10: Python in jupyter notebook_

Using the steps above we documented our code into jupyter notebook
![Final Jupyter notebook ](https://github.com/user-attachments/assets/b8c12596-3c38-4e39-8173-39741bea6278)


_Image 11: Jupyter Notebook with Markdown, Python code cell, and the output of the code cell_

Visit the [Jupyter Notebook Documentation](https://bit.ly/4g5dy7Z) for more details on how we documented the code.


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

