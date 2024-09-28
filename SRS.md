[Section 1](#section)<br/>
[Section 2](#section-2)<br/>
[Section 3](#section-3)<br/>

# Section 1

## Functional Requirements(Part 2)

## Metrics Tracking
Metrics tracking is essential for evaluating the chatbot’s performance and identifying areas for improvement.

### Installation
Users will install a dedicated metrics tracking tool (e.g., Prometheus or a custom-built module) integrated into the chatbot system. A step-by-step guide will walk through the setup, explaining how to connect the chatbot to the metrics dashboard. The user experience is focused on making sure the installation is seamless and requires minimal technical effort, particularly for non-developers.

### Configuration
Configuration involves setting up the metrics that need to be tracked—e.g., correct answers, incorrect answers, user engagement, etc. Users can choose which metrics to enable via a UI panel, allowing non-technical administrators to configure without touching the code. The experience is designed to be intuitive, allowing users to adjust thresholds and customize the analytics according to their preferences.

### Implementation
This section will detail how the metrics are integrated into the chatbot at a code level, with hooks into specific actions like responses and user interactions. For developers, this section provides example code snippets, showing how to inject the tracking feature into the Python codebase, focusing on Streamlit and LangChain integration. The user experience here focuses on understanding how these features influence the backend, helping technical team members contribute to this feature.

### Usage
This section explains how users can access and interpret the metrics. It walks through the dashboard UI, showing where metrics such as response time and accuracy are displayed. For an administrator, the experience involves monitoring real-time chatbot performance and generating periodic reports. The experience emphasizes simplicity in accessing and understanding the data, with insights like “Most Common Queries” visualized through charts.

### Troubleshooting
Common user problems such as metrics not recording correctly or dashboard visualization issues are covered. For example, users may encounter situations where engagement data is missing—troubleshooting steps include checking server logs, verifying installation of tracking modules, and ensuring network connectivity. The focus is on guiding users to resolve issues quickly and effectively, ensuring minimal disruption to chatbot performance.

## Conversation History
The chatbot’s ability to maintain a conversation history enhances user engagement by providing context and continuity during sessions.

### Installation
The conversation history module is set up as part of the chatbot’s backend, using a database (e.g., MongoDB or Firebase) to store user interactions. For non-technical users, a pre-built script will simplify the installation, offering minimal setup steps. The user experience is tailored to allow an easy setup without requiring deep technical knowledge.

### Configuration
Users can configure the length of stored history and set limits for data retention to ensure privacy. This section will guide users through setting up conversation history rules (e.g., keeping history for 30 days or until the user logs out). The experience focuses on providing flexibility, letting administrators adjust retention settings through a simple UI.

### Implementation
For developers, this section explains how conversation logs are stored and accessed at a technical level, showing code examples for integrating logs with database systems. The goal is to help developers build, expand, and troubleshoot the history feature as needed, focusing on Streamlit integration and log management. The user experience here is more technical but emphasizes understanding how changes impact the chatbot’s flow.

### Usage
This section is designed for users to learn how to view their conversation history during and after a session. For instance, they can scroll through previous queries without losing their place in the conversation. Additionally, this section provides guidance on exporting history logs for further analysis, particularly for academic and research purposes. The experience is smooth, with features that allow users to seamlessly switch between current and past interactions.

### Troubleshooting
Common issues like missing history logs or incorrect session storage are addressed here. For example, if a user’s previous conversation is not displaying correctly, the guide walks them through verifying database connections, checking for network disruptions, and ensuring proper configuration. The focus is on quick fixes that allow users to regain access to their conversation history without requiring deep technical support.

## Rating System
The rating system allows users to provide feedback on the chatbot’s responses, improving overall accuracy and user satisfaction.

### Installation
Installation of the rating system involves embedding UI components (e.g., thumbs-up/thumbs-down icons) into the chatbot interface. The guide will walk the user through adding this to their Python/Streamlit interface, offering a streamlined script for non-technical users. The experience is centered on simplicity—ensuring that users can install the system without needing to write complex code.

### Configuration
Users can configure how the ratings are recorded and processed, such as linking to metrics tracking for deeper insights. For non-technical users, this section explains how to adjust feedback thresholds via the chatbot’s settings page. The experience ensures flexibility, letting users customize how feedback impacts chatbot behavior or accuracy reporting.

### Implementation
This section will provide developers with insight into how the rating system integrates into the chatbot logic, including hooks that update chatbot behavior based on ratings. Code snippets explain how to track and store ratings for later analysis, focusing on integration with metrics tracking systems. The experience is geared towards developers but ensures clear explanations for how feedback loops work.

### Usage
Users will be guided on how to rate chatbot responses, with real-time feedback loops displayed in the interface (e.g., icons changing after clicking). Administrators will learn how to view and interpret rating data, and use it to adjust the chatbot’s training. The user experience ensures that feedback collection is intuitive and non-intrusive to the conversation flow.

### Troubleshooting
If users experience issues like ratings not being stored or incorrect data appearing in reports, this section will provide steps to resolve them. The guide includes troubleshooting server-side storage issues, UI glitches, and incorrect configuration settings. The focus is on helping users and administrators quickly resolve feedback-related issues, ensuring minimal disruption to user interactions.

# Section 2

## Backend Architecture Diagram

The backend architecture integrates several core components—Docker, Mamba, Streamlit, and Jupyter—to create a flexible, scalable environment for the AI chatbot. Each component plays a unique role in ensuring the chatbot runs smoothly, allowing both development and deployment to happen efficiently.

### Installation
* Docker: Docker serves as the containerization tool, enabling the entire environment to be packaged into a single container. This allows the chatbot and its dependencies to run consistently across different systems (Windows, macOS, and Linux).
  * The user can install Docker by following the official installation guide, focusing on a few critical commands that set up the environment.
Once Docker is installed, pulling the project repository from GitHub and building the container is straightforward, ensuring minimal user input.

* Mamba: Mamba creates a lightweight virtual environment to manage the dependencies of the project efficiently, especially given the heavy requirements of tools like Streamlit and Jupyter.
  * The installation involves setting up a Python environment where Mamba is used instead of Conda, significantly improving performance during dependency resolution.
  * Users install Mamba through a few simple commands, and it automatically integrates into Docker for further isolation and reproducibility.

* Streamlit: This framework powers the chatbot's front-end, connecting the user interface with the backend logic. Streamlit is installed within the Docker container through a requirements file, ensuring that it runs the latest stable version.
  * Once installed, Streamlit enables easy web-based interfaces, allowing users to interact with the chatbot through their browsers.

* Jupyter: Jupyter is used for data analysis, monitoring, and documentation within the development environment. The installation of Jupyter ensures that data scientists or developers can interact with the chatbot data or logs via a familiar interface.
  * Inside Docker, Jupyter is installed along with other dependencies, making it accessible through the browser when the container is running.

### Configuration
* Docker: Docker is configured through a Dockerfile, which defines how the chatbot environment is set up. This file includes steps to install Python, Mamba, Streamlit, and Jupyter, ensuring that all components work harmoniously together.
  * Docker Compose may also be used to manage multiple services, like running the chatbot and its databases (e.g., MongoDB or MySQL) concurrently.
  * The configuration also includes port forwarding, allowing users to access the chatbot and Jupyter Notebook through specific ports (e.g., 5001 for Streamlit, 8888 for Jupyter).

* Mamba: Mamba is configured through an environment.yml file, which lists all the necessary dependencies. This ensures that the virtual environment is consistently set up across different machines, avoiding dependency conflicts.
  * Users can customize this configuration to include specific versions of packages or add/remove libraries as needed.

* Streamlit: Streamlit’s configuration includes settings for optimizing performance, handling sessions, and managing user inputs. These settings are stored in the Streamlit config file, which defines how the front-end interacts with the backend.
  * The chatbot’s UI can be customized through Streamlit’s simple configuration settings, allowing for rapid adjustments based on user feedback or project requirements.

* Jupyter: Jupyter’s configuration includes access controls, port settings, and extensions that enhance the development workflow. Users can configure notebooks to access chatbot logs or metrics, streamlining the debugging and optimization process.
  * It also supports real-time collaboration among team members working on data analysis or documentation.

### Implementation
* Docker: Docker manages the entire system's deployment, ensuring that the chatbot, data storage, and related services are encapsulated in a container. This allows seamless movement from development to production.
  * In the implementation phase, Docker is responsible for maintaining the environment’s consistency, especially when team members develop different parts of the chatbot.

* Mamba: Mamba provides an isolated environment where all dependencies, including the chatbot’s AI libraries, are installed. This ensures that there are no version conflicts and that the AI models work reliably.
  * The virtual environment simplifies testing and development by keeping all tools (such as LangChain, FAISS, and AI libraries) in a controlled space.

* Streamlit: Streamlit serves as the bridge between the chatbot’s backend (running AI models) and the user interface, enabling users to query the chatbot directly through a web browser.
  * It dynamically updates the UI based on user inputs, ensuring that the chatbot responds in real time. This interaction is powered by the backend Python scripts running within Docker and Mamba.

* Jupyter: Jupyter is used for development purposes, such as testing the chatbot’s responses, tracking metrics, and analyzing data logs. Developers can run queries through Jupyter notebooks to test the chatbot without needing to use the Streamlit UI.
  * Additionally, Jupyter can be used to document the development process, making it easier for team members to collaborate on bug fixes or improvements.

### Usage
* Docker: The Docker container allows end users (e.g., administrators or developers) to run the chatbot on any machine without needing to configure the environment manually. Docker ensures that the chatbot behaves the same, regardless of the host system.
  * Once the container is up and running, users can access the chatbot through the Streamlit interface via a browser, while developers can use Jupyter notebooks for backend monitoring or testing.

* Mamba: Mamba allows users to install new libraries or update existing ones without affecting the system globally. This makes it easy to add features or fix bugs in the chatbot without breaking other components.
  * Developers will primarily interact with Mamba during the chatbot’s development phase, installing additional packages as needed to improve functionality or add features.

* Streamlit: Streamlit provides the primary user interface for interacting with the chatbot. Users ask questions, get responses, and see related metrics (such as response time) all through this intuitive interface.
  * The chatbot's behavior can be adjusted or enhanced via the Streamlit front-end, where new features like rating buttons or conversation history can be easily integrated.

* Jupyter: Jupyter allows developers and administrators to monitor the chatbot’s performance by accessing logs and metrics. It also provides a space to perform advanced analysis, such as response time trends or common user queries.
  * Users can also use Jupyter to visualize performance metrics or debug any issues that arise during chatbot interactions.

### Troubleshooting
* Docker: If the chatbot is not running properly, Docker logs will provide detailed information about what went wrong during the container's execution. Common issues include missing dependencies or incorrect port forwarding, which can be quickly resolved by inspecting the docker-compose.yml file or Dockerfile.
  * Users will be guided through checking container status with docker ps, stopping/starting services, and inspecting logs for errors.

* Mamba: Dependency conflicts or missing packages in the Mamba environment can be common issues. If the chatbot is not responding correctly, troubleshooting steps involve checking Mamba logs, reinstalling dependencies, or rolling back to a previous environment configuration.
  * Users will also be shown how to recreate the environment from scratch if needed, ensuring that dependency issues are resolved.

* Streamlit: If the chatbot UI isn’t loading or responding as expected, checking the Streamlit logs can reveal issues such as session timeouts, incorrect API calls, or user input errors.
  * Troubleshooting steps will guide users through verifying that the chatbot’s backend is running correctly, ensuring that the frontend can communicate with it via the correct ports and APIs.

* Jupyter: If Jupyter notebooks are not loading or are returning errors, users will be guided through checking network configurations and ensuring the notebook server is running. Common issues such as port conflicts or memory overload will also be addressed.
  * This section will provide steps to restart the Jupyter server, verify installation paths, and resolve any missing kernel issues.

## Section 3

