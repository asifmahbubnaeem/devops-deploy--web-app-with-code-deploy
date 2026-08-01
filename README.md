<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Deploy a Web App with CodeDeploy

**Project Link:** [View Project](http://nextwork.ai/projects/aws-devops-codedeploy-updated)

**Author:** asif naeem  
**Email:** asifnaim0123@gmail.com

---

![Image](http://nextwork.ai/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-devops-codedeploy-updated_val-27)

---

## Introducing Today's Project!

In this project, I will demonstrate automate deployment. I'm doing this project to learn how we can use AWS codeDeploy to automate the continious deplyment and rollback in case of any failure happens.

### Key tools and concepts

Services I used were
CloudFormation, codeDeploy, codeDeployment group.
Key concepts I learnt include the automation process of the deploymnet using codeDeploy and codeDeployment group

### Project reflection

This project took me approximately two and half hours. The most challenging part was identifyting the failing due to older build It was most rewarding to see the web application in live.

This project is part five of a series of DevOps projects where I'm building a CI/CD pipeline! I'll be working on the next project as soon as I get a chance.

---

## Deployment Environment

To set up for CodeDeploy, I launched an EC2 instance and VPC because this instance will be used to deploy our project and will be accessible to the user.

Instead of launching these resources manually, I used cloudformation .When I need to delete these resources I have also created a stack configuring delete all resources for a rollback.

Other resources created in this template include internet gateway, security group, route table, ec2 instance, server role, public subnet, public subnet route table association. They're also in the template because this will be easy to replicate later.

![Image](http://nextwork.ai/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-devops-codedeploy-updated_val-5)

---

## Deployment Scripts

Scripts are like combination of commands that can run automatically to perform one or more tasks. To set up CodeDeploy, I also wrote scripts to intsall dependecies and configure the installed servers/softwares to work in a controlled way.

The 'install_dependencies will install tomcat and apache & configure the tomcat ocnfig file.

The start_server.sh will start the tomcat and apache server.
It also makes sure that if ec2 instance reboots then the servers will be restarted as well.

The stop_server.sh will stop the services by checking if the services are already in running state.

---

## appspec.yml

Then, I wrote an appspec.yml file to provide instrction what actions need to be performed when in which order. The key sections in appspec.yml are defining source & destination of the files, defining hooks, that defines the specific actions in sequencial order needs to be performed based on a event triggers.

I also updated buildspec.yml because to add the scripts and appsec.yml file in the war artifact while building the project. Without this the codeDeploy will not be able to perform it's task.

![Image](http://nextwork.ai/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-devops-codedeploy-updated_val-12)

---

## Setting Up CodeDeploy

A deployment group is a collection of EC2 instances those are grouped to deploy something together. A CodeDeploy application is like a main folder of our deployment project. It helps us organize everything related to deploying one application.

To set up a deployment group, you also need to create an IAM role to get access & manage AWS resources on our behalf. So that it can have access to EC2 instances, read build artifacts from s3 bucket, write caloudwatch logs, updating auto scaling groups.

Tags are helpful for targetting the specific ec2 instance for deployment, self-documnetation and future integration. I used the tag role:webserver to tag the ec2 instance created earlier for the deployment.

![Image](http://nextwork.ai/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-devops-codedeploy-updated_val-18)

---

## Deployment configurations

Another key settings is the deployment configuration, which affects the rollout. I used CodeDeployDefault.AllAtOnce, so that it deploys all instances in the deployment group at the same time, which is riskiest in case of any issue, it would be found in all the instances , not a practical approach for production, where we would pick oneAtaTIme of halfatOnce which deploys the new changes slowly but with a better safety mechanism for any major bug in production.

In order to connect codeDeploy with ec2 instance we need and agent which is actually a software that carries the instructions from codeDeploy to ec2 instances, we also configured to update in 14 days to keep our agent updated with the latest AWS codeDeploy agent version.

![Image](http://nextwork.ai/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-devops-codedeploy-updated_val-20)

---

## Success!

A CodeDeploy deployment is a single update to our applications, with its own uniqueID and hostory. The difference to a deployment group is it defines where our code should be deployed(ec2 instance with tag webserver) and how the deploymnet should behave(like allatonce config).
On the other hand, Deployment: is actual excecution event. It defines what and when. It is a real time action of taking a specific version of our code (zip version from s3 bucket) and pushiing it live to our deploymnet group.
Think of deployment group as the shipping address and delivery instructions, while the deployment is the actual package being delivered today.

I had to configure a revision location, which means codeDeploy will look for the build artifacts. We are using s3 bucket that storing our WAR file, so that codeDeploy would know where to find the latest version of our web app, it is deploying to deploymnet EC2 instances.  My revision location was s3://nextwork-devops-cicd-asifmahbubnaeem/nextwork-devops-cicd

To check that the deployment was a success, I visited
http://ec2-47-128-146-120.ap-southeast-1.compute.amazonaws.com/
 I saw the webpage diplaying my name on it.

![Image](http://nextwork.ai/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-devops-codedeploy-updated_val-27)

---

## Disaster Recovery

In a project extension, I decided to create an intentional error which should cause a build fail and I want to check for rollback error deploymnets. The intentional error I created was stop script re-written to stop the httpd service with incorrect ;systemctll' command. This will cause the deployment to fail because the script will not be able to stop  the services.

I also enabled rollbacks with this deployment, which means for error in codeDeployment will go back to previous successfull version.

Start your answer with 'When my deployment failed, the automatic rollback was introduced by manual retry. To actually recover from from failure to rollback I'd have to revert to previous known-good version of the application. In production environments more advanced tools are implemented.

![Image](http://nextwork.ai/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-devops-codedeploy-updated_rollback-validation-upload)

---

---
