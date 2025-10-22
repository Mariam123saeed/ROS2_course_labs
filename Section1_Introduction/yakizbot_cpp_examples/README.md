# section 3: Introduction to ROS 2  
Udemy Course: *Self-Driving and ROS 2 – Learn by Doing! Odometry & Control*

---

## Key Concepts

- **What is ROS and why it was created:**  
  ROS (Robot Operating System) is a flexible framework for writing robot software.  
  It was created to make robot programming modular, reusable, and easier to manage.

- **Differences between ROS 1 and ROS 2:**  
  ROS 2 improves communication, adds real-time support, multi-robot capabilities, and better security.

- **ROS 2 Architecture (Nodes, Topics, Messages, Publishers, Subscribers):**  
  - **Node:** A program that performs a specific task.  
  - **Topic:** A communication channel between nodes.  
  - **Message:** The data format shared between nodes.  
  - **Publisher:** Sends data (messages) to a topic.  
  - **Subscriber:** Receives data from a topic.

- **Messaging Between Processes:**  
  Communication in ROS 2 follows a *publish/subscribe* model — one node publishes data to a topic, another subscribes to it.

- **Package Management:**  
  Packages organize your ROS 2 code and resources (source files, launch files, dependencies).

- **Workspace Structure:**  
  The workspace (like `yakizbot_ws`) contains multiple packages and is built using `colcon build`.

---

## Practical Lab: 
- simple_publisher.cpp → publishes a message every 1 second.
- simple_subscriber.cpp → receives and prints the message.


### Create and Build a Workspace
```bash
mkdir -p ~/yakizbot_ws/src
cd ~/yakizbot_ws
colcon build
source install/setup.bash
