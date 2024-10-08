1. [Installation steps](#Installation-steps)<br/>
2. [Configuration](#Configuration)<br/>
3. [Implementation](#Implemantation)<br/>
4. [Usage](#Usage)<br/>
5. [Troubleshooting](#Troubleshooting)<br/>

---

## **1. Installation Steps**

1. **Add Jupyter as a Requirement**  
   Add Jupyter in the `requirements.txt` file.  
   ![Image](WhatsApp Image 2024-10-05 at 13 15 21_7d825322)

2. **Copy Requirement to Docker**  
   ![Image](WhatsApp Image 2024-10-05 at 13 16 23_bdd7d7a2)

3. **Install Jupyter**  
   Run:  
   ```
   pip install jupyter
   ```
   Or directly add it to the Dockerfile.  
   ![Image](WhatsApp Image 2024-10-05 at 13 16 02_4bee5c57)

4. **Check Installation**  
   ```
   jupyter --version
   ```

5. **Open Jupyter**  
   ```
   jupyter notebook
   ```

---

## **2. Configuration**

1. You can configure Jupyter by running:  
   ```
   jupyter notebook --generate-config
   ```

2. Configure the port and other settings.  
   
![image](https://github.com/user-attachments/assets/0d82efbc-5a53-40ac-91c7-3c961f51956d)

3. Access the notebook:  
   ```
   jupyter notebook
   ```
   ![Image](WhatsApp Image 2024-10-05 at 13 05 42_0fa1122c)

---

## **3. Implementation**

This ensures Jupyter is implemented.  
![Image](WhatsApp Image 2024-10-05 at 13 12 16_822c81c2)

---

## **4. Usage**

1. **Use Jupyter in Docker**  
   ![Image](WhatsApp Image 2024-10-05 at 13 11 36_3d524820)

2. **Markdown and Python**  
   You can write notes in Markdown using:  
   - `#` for titles  
   - `##` for major headings  
   - `###` for subheadings  
   - `-` for bullet points  

   Example:  
   ```python
   print("Hello, World - Team 2!")
   ```

   ![Image](image)

---

## **5. Troubleshooting**

1. **Check for Port Conflicts**  
   Run the container on different ports if there are conflicts:  
   ```
   docker run -p 82:82 -p 5002:5002 -p 6002:6002 team2-app
   ```