# ECS Demo Application

Simple Node.js application for AWS ECS Fargate deployment.

## Run Locally

npm install
npm start

## Docker

docker build -t ecs-demo .
docker run -p 3000:3000 ecs-demo