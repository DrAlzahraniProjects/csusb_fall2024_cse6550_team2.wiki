## Requirements
### Checklist for windows-
  * Docker file already installs the necessary tools like ```wget``` and Miniconda as these are used to manage python packages
  * Mamba is installed via Conda 
  * Miniconda Installation
  * Ensure Windows Subsytem for Linux (WSL) is set up for linux environment
### Checklist for macOS-
  * Install Miniconda or Anaconda
  * Ensure Homebrew is Installed
## Installation
  * Run the following command to create mamba environment for Mistral AI
   ```bash
      mamba create -n mistral_env python=3.11
   ```
  * Activate the environment
   ```bash
      conda activate mistral_env
   ```
  * Add this below command to the present docker file for Mistral AI installation via Mamba environment 
   ```bash
      RUN /bin/bash -c "source ~/.bashrc && mamba install mistral -c conda-forge"
   ```

 ![mistralimg1](https://github.com/user-attachments/assets/d6cfb776-acec-4d1e-a1fd-82e519793ca6)

    
  * As Hugging face models are used, in the ```requirements.txt``` file make sure to check ```transformers>=4.0``` command
Need to add GPU settings

![mistral5](https://github.com/user-attachments/assets/f487bccf-cae0-4d43-83f3-4dae2593a415)


## Configuration
 * Need to install Mistral dependencies like ```langchain-mistralai```
 * API key configuration and model initialization helps to access and initialize Mistral
 1. API key configuration:
 * Loads Mistral API key from an environment file (```bash .env```) for secure API access

  ```bash
     load_dotenv()
     MISTRAL_API_KEY = "your_mistral_api_key"
  ```

![mistralimg3](https://github.com/user-attachments/assets/13b87a2e-54ad-42ee-a3ae-9e6c3d2a953f)


 2. Model Initialization:

 * Helps to generate responses for user queries
 ```bash
    from langchain_mistralai.chat_models import ChatMistralAI
    model = ChatMistralAI(model='open-mistral-7b')
  ```

![mistralimg2](https://github.com/user-attachments/assets/c536a0f1-c300-4b37-b140-035b7ca58607)

## Implementation
 1. Load Mistral Model:
 *  In ```query_rag``` function, initialize the Mistral AI model to handle chatbot's responses
 ```python
    # Load environment variables
    load_dotenv()
    MISTRAL_API_KEY = os.getenv("MISTRAL_API_KEY")

    def query_rag(query):
    # Define and load the Mistral model
    model = ChatMistralAI(model='open-mistral-7b')
    print("Mistral Model Loaded")

    # ... (rest of the retrieval and document handling code)
 ```

 

