# task_8
step1:  Running contianer locally.
<img width="1918" height="983" alt="running _container" src="https://github.com/user-attachments/assets/23d4f62c-81a3-4e5c-95a6-07ad1b32fea3" />

step2:  deployed service on cloud.
<img width="1913" height="1077" alt="deployed_service" src="https://github.com/user-attachments/assets/d3a09d76-4c90-41a8-990f-fe0c9ff7ff37" />

step3:  Docker file code.
# Use a base image
FROM ubuntu:latest

# Set working directory
WORKDIR /app

# Copy files into the image
COPY . /app

# Install dependencies (example)
RUN apt-get update && apt-get install -y curl

# Define the command to run
CMD ["echo", "Hello, Docker!"]


 short note> This container runs a Python Flask web app that responds with “Hello from my Dockerized Cloud App!” It demonstrates how Docker packages code and dependencies together, making the application portable and easy to deploy on cloud platforms.
