Topics are named channels over which data can be exchanged. They facilitate communication between different parts of a robot system by allowing nodes to publish and subscribe to messages.

Here are some key points about ROS 2 topics:

## Publish/Subscribe Model:

*  **Publisher**: A node that produces messages and sends them to a specific topic.
*  **Subscriber**: A node that receives messages from a specific topic.


<figure>
<p align="center">
<img width="400" alt="" src="https://github.com/user-attachments/assets/1fed1b47-2aaf-4da4-a5b8-d41ad44e164f">
</p>
</figure>

**Message Types:** Each topic has a specific message type. For example, a topic might use a message type designed to hold sensor data, control commands, or status updates.