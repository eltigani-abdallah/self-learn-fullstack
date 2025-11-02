
### Table of contents
- [[Roadmap#**Intro**|Intro]] 
- [[Roadmap#**Master Checklist**|Master checklist]]


### **Intro**
[[Roadmap#Table of contents|Table of contents]]

so, from the <a href="https://roadmap.sh/full-stack">roadmap page</a> for Full stack dev, you need a couple steps that are totally small and doable, teeny weeny steps such as learning  to code HTML/CSS and node.js, easy peasy and not difficult at all, as seen below:

![[full-stack.pdf]]


each one of these yellow squares has its own roadmap, which is really helpful since they're languages and frameworks of their own. a couple of them I already learned at school but the majority is still a mystery.


Anyway, I'll be separating each yellow node into its own folder to make a sort of documentation for the languages as I go, but hopefully I'll be able to learn everything before graduating and beat out the web devs at school.

this page will also contain a checklist of the items on the roadmap above to observe progression, if a topic has a checkpoint then that point will be placed below the previous topic.

I'll also be putting files on github so this will become one big repository, if possible I'd like to have it end in a fancy site that I can use as a portfolio to contain other projects. hopefully.


---

### **Master Checklist**
[[Roadmap#Table of contents|Start of Page]]

**Topics**: 
- [[Roadmap#**Frontend** |Frontend]]
	- [[Roadmap#^820406 |HTML]]
	- [[Roadmap#^bb1320|CSS]]
	- [[Roadmap#^a1e1fb|JavaScript]]
	- [[Roadmap#^8f3177|npm]]
	- [[Roadmap#^be2e40|Git]]
	- [[Roadmap#^0f2a4c|Github]]
	- [[Roadmap#^065603|Tailwind CSS]]
	- [[Roadmap#^a5aaad|React]]
	Checkpoints:
	- [[Roadmap#^47b12f|Static webpages]]
	- [[Roadmap#^4f9bcb|Interactivity]]
	- [[Roadmap#^56740d|External packages]]
	- [[Roadmap#^b4a430|Collaborative work]]
	- [[Roadmap#^6a7ff1|Frontend Apps]]

- [[Roadmap#**Backend** |Backend]]
	- [[Roadmap#^dfe2c7|Node.js]]
	- [[Roadmap#^486763|PostgreSQL]]
	- [[Roadmap#^63ade3|RESTful APIs]]
	- [[Roadmap#^76e32c|JWT Auth]]
	- [[Roadmap#^efb565|Redis]]
	Checkpoints:
	- [[Roadmap#^2b04dd|CLI Apps]]
	- [[Roadmap#^da2970|Simple CRUD apps]]
	- [[Roadmap#^44dc60|Complete App]]

- [[Roadmap#**DevOps** |DevOps (coming soon)]]
	- [[Roadmap#^cce678|Linux Basics]]
	- [[Roadmap#^16290b|Basic AWS services]]
	- [[Roadmap#^6ad017|Monit]]
	- [[Roadmap#^3a07ad|Github Actions]]
	- [[Roadmap#^66e42e|Ansible]]
	- [[Roadmap#^bdf742|Terraform]]
	Checkpoints:
	- [[Roadmap#^cecdba|Deployment]]
	- [[Roadmap#^244e61|Monitoring]]
	- [[Roadmap#^bd0685|CI/CD]]
	- [[Roadmap#^246c1a|Automation]]
	- [[Roadmap#^335557|Infostructure]]

The checkboxes will be filled when I don't feel intimidated by a language, NOT full mastery. for example I've always been intimidated by CSS despite having touched on it before.

also, you can track your progress on roadmap.sh itself, just click a topic and you'll find a drop-down menu on the top right, next to the X button.

#### **Frontend**
[[Roadmap#**Master Checklist**|Topics]]

The stuff that the user sees, text, images, formatting, etc.

- [ ] [[HTMLRoadmap]]
	Hyper Text Markup Language: this is what makes up the content of a page, unformatted and not visually pleasing. this is the text of the book itself, if we think of a page as an actual page. can also put in images but they'll just plop in right below the text depending on where it is in the code. 
 ^820406
- [ ] CSS
	Cascading Style Sheet: this is what makes the page look aesthetically pleasing, colors, putting text and images in certain areas, could even go as far as making animations with this thing, it's insane.
 ^bb1320
- [ ] <u><b>Checkpoint: Static Webpages</b></u>
	Create a static webpage using HTML and CSS. doesn't have to be the best ever, just make a page that show content and that's it. no need for fancy animations or anything but it can't be too basic.
 ^47b12f
- [ ] JavaScript
	The programming language of the internet, can be used to manipulate and change HTML and CSS content and also manipulate data
 ^a1e1fb
- [ ] <u> <b>Checkpoint: Interactivity</b></u> 
	Create a website that the user can interact with, roadmap suggests the following examples: ^4f9bcb
	-  To-Do list app
	-  Basic calculator
	-  Github profile retriever (by inputting usernames)
	
- [ ] npm
	 package manager for JavaScript and Node.js
	  ^8f3177
- [ ] <u><b>Checkpoint: external packages</b></u>
	Create a project that uses an external package installed by npm.
	Project ideas include:  ^56740d
	- webpage to show current time in multiple timezones, can use Dayjs for the time and micromodal for creating a modal to allow for selection of time zone
- [ ] Git
	Version control system that is used to, well, control versions of a certain program or   application. useful for returning to previous states of a certain feature or  to develop a feature without breaking anything else
	 ^be2e40
- [ ] Github
	 The site that hosts the versions being controlled by Git.
 ^0f2a4c
- [ ] <u><b>Checkpoint: Collaborative Work </b></u>
	create a project to work with other people. personally I'm gonna skip that because I already   do it at my coding school.
	
	but whatever it is that you choose to work on, make sure to collaborate using different    branches, commits etc. it's extremely satisfying to have an error-less version control
	 ^b4a430
- [ ] Tailwind CSS
	A CSS framework that helps style sites further by adding atomic classes to build any design   directly in your markup. 
	(I have no idea what any of this means; I just paraphrased it to avoid  direct plagiarism from  roadmap)
	 ^065603
- [ ] React
	most popular JavaScript library for creating user interfaces. can also be used for mobile    applications using React Native.
	 ^a5aaad
- [ ] <u><b>Checkpoint: Frontend Apps </b></u>
	Final checkpoint for frontend development, aren't you proud of yourself for getting here?
	anyway, <u>build a frontend app using everything above</u>. 
	
	the roadmap says that you can skip tailwind CSS and React, but I think that it's best to learn them anyway. this roadmap is not exhaustive according to roadmap itself and having one or both of these would be good for building momentum in case you decide to switch to frontend for whatever reason. ^6a7ff1

#### **Backend**
[[Roadmap#**Master Checklist**|Topics]]

The stuff that the user does NOT see, servers, databases etc.

- [ ] Node.js
	Open source and cross platform JavaScript runtime environment, useful for almost any kind of tool
 ^dfe2c7
- [ ] <u><b>Checkpoint: CLI Apps</b></u>
	At this point you should be able to build CLI applications using Node.js or whatever backend programming language you picked.
	
	You should be able to build a CLI application that can: 
	
	- Read and write files
	- Parse command line arguments
	- Make HTTP requests
	- Parse JSON
	- Use a third-party library (e.g. a library for parsing CSV files)
	- Use a third-party API
	
	Here are some ideas for CLI applications you can build: ^2b04dd
	
	- Create a CLI application that takes a URL and a CSS selector arguments and prints the text content of the element that matches the selector. **Hint** you can use [cheerio](https://github.com/cheeriojs/cheerio)
	- An application that optionally takes two dates and prints the most starred GitHub projects in that date range. **Hint** you can use [GitHub's search API](https://developer.github.com/v3/search/#search-repositories)
	- Bulk rename files in a directory. **Hint** you can use [fs](https://nodejs.org/api/fs.html) and [path](https://nodejs.org/api/path.html)
	- Write a CLI application that takes a path as input and compresses all the images in that directory. It should accept an option for output path; if the output path is not given it should compress images in place otherwise write the compressed images to the output path. **Hint** you can use [sharp](https://github.com/lovell/sharp).

- [ ] PostgreSQL
	Also known as Postgres, is a free and open-source relational database management system emphasizing extensibility and SQL compliance.
 ^486763
- [ ] <u> <b>Checkpoint: Simple CRUD Apps</b></u> 
	**CRUD** stands for **Create, Read, Update, and Delete**. These are the four basic operations you can perform on any data when working with web applications, databases, and APIs.
	
	Now that you know about programming language and the databases, you should be able to build a simple CLI application that interacts with database. We haven't talked about the APIs yet but you don't need an API to practice CRUD operations. Here are some of the CLI applications you can build to practice CRUD operations: ^da2970
	
	- A simple todo list application for the CLI with the following options:
    - `--new` to add a new todo item
    - `--list [all|pending|done]` to list the todo items
    - `--done [id]` to update a todo item
    - `--delete [id]` to delete a todo item
    - `--help` to list all the available options
    - `--version` to print the version of the application
	
- [ ] RESTful APIs
	 REST, or REpresentational State Transfer, is an architectural style for providing standards between computer systems on the web, making it easier for systems to communicate with each other.
 ^63ade3
- [ ] JWT Auth
	JWT stands for JSON Web Token is a token-based encryption open standard/methodology that is used to transfer information securely as a JSON object.
 ^76e32c
- [ ] Redis
	 Redis is an open source (BSD licensed), in-memory data structure store used as a database, cache, message broker, and streaming engine. Redis provides data structures such as strings, hashes, lists, sets, sorted sets with range queries, bitmaps, hyperloglogs, geospatial indexes, and streams.
 ^efb565
- [ ] <u><b>Checkpoint: Complete App </b></u>
	At this point, you should have everything that you need to build a complete application that:
	
	- Has a responsive frontend that users can interact with
	- Has a backend API that is secured with JWT authentication
	- Has a database that stores data
	
	At this point you should practice building as much as you can on your own to solidify your  knowledge. If you need inspiration, here are some ideas:
	
	- Build a simple blogging application where users can register, login, setup their blog and write posts.
	- A single page site builder where users can pick a template, modify it and publish it. **Hint** you will need filesystem to store the design templates. Template files will have placeholders that you will need to replace with user data.
	- Build a simple e-commerce application which will have two types of users i.e. **Sellers** who can: Register as Seller, Login, Setup their store, Add products, Edit products, Delete products, View Received Orders, Update Order Status (Pending, Shipped, Delivered), **Buyers** who can register, Login, Browse products by all sellers, Add products to cart, Checkout, View order history, View order status, Cancel order, View seller profile, View seller products
	
	These are just some ideas to get you started. You can build anything you want. The goal is to practice building a complete application from scratch. ^44dc60

#### **DevOps**
[[Roadmap#**Master Checklist**|Topics]]

Integration and automation of development and delivery.

- [ ] Linux Basics
	Knowledge of UNIX is a must for almost all kind of development as most of the code that you write is most likely going to be finally deployed on a UNIX/Linux machine. Linux has been the backbone of the free and open source software movement, providing a simple and elegant operating system for almost all your needs.
 ^403d82  ^cce678
- [ ] Basic AWS Services
	AWS has several services but you don't need to know all of them. Some common ones that you can start with are EC2, VPC, S3, Route 53, and SES. ^16290b
	- [ ] EC2
		Amazon Elastic Compute Cloud (EC2) is a web service that provides resizable compute capacity in the form of virtual servers, known as instances.
		
	- [ ] Route53
		Route53 is AWS's Domain Name System (DNS) service that plays a critical role in connecting user requests to your web application or other resources within your infrastructure.
		
	- [ ] SES
		Amazon SES (Simple Email Service) is a scalable, flexible, and cost-effective cloud-based email service that is specifically designed for developers, marketers, and businesses to send and receive marketing, transactional, and notification emails
		
	- [ ] VPC
		VPC stands for **Virtual Private Cloud** and is an essential service provided by AWS that allows you to create a private, isolated section within the AWS cloud, where you can define your own virtual network. It offers a more secure and controlled environment, enabling you to easily launch and manage your resources within your personal network.
		
	- [ ] S3
		S3 is a service that allows you to store files in the cloud. It's a simple service that you can use to store files and serve them to your users.
 
- [ ] <u><b>Checkpoint: Deployment</b></u>
	Now that you know the basics of AWS, you should be able to deploy your application to AWS. You don't need to use all the AWS services, here is what you can probably get started with: ^cecdba
	
	- Setup an EC2 instance using any AMI (e.g. latest version of Ubuntu)
	- SSH into the EC2 instance using the key pair you created
	- Install Node.js on the EC2 instance
	- Install Git on the EC2 instance
	- Clone your application from GitHub
	- Install and configure database on the EC2 instance (e.g. PostgreSQL)
	- Make sure that the security group of the EC2 instance allows HTTP and HTTPS traffic
	- Try to access your application using the public IP address of the EC2 instance
	- Purchase or setup a domain name using Route53 (or any other domain name provider) and point it to the public IP address of the EC2 instance
	- Setup HTTPs using [certbot](https://roadmap.sh/guides/setup-and-auto-renew-ssl-certificates)
	- And voilla! You have deployed your application to AWS!
 
- [ ] Monit
	When it comes to monitoring the health of your applications, there are several different options available. My favorite monitoring stack is Prometheus and Grafana, but it can be a bit overwhelming to set up and configure. If you're looking for a simpler solution, **Monit** is a great alternative that can be utilized to monitor and manage system resources such as services, processes, files, directories, devices, and network connections, making your application more reliable and resilient to issues like crashes, unresponsiveness, or resource exhaustion.
 ^f865f5  ^6ad017
- [ ] <u> <b>Checkpoint: Monitoring</b></u> 
	You should now implement monitoring and autorestarts for your application using monit. Regarding autorestarts, you can also use [pm2](https://pm2.keymetrics.io/).

	Here are some of the monitors you should implement for the application.
	
	- CPU Usage
	- Memory Usage
	- Disk Usage
	- Network Usage
	- Service Availability
	- Process Availability
	
	Monit comes with existing configurations for many services. You can find them in `/etc/monit/conf-available`. You can copy them (and modify if required) to `/etc/monit/conf-enabled` to enable them.
	   ^244e61
- [ ] <u><b>Checkpoint: Monitoring</b></u>
	You should now implement monitoring and autorestarts for your application using monit. Regarding autorestarts, you can also use [pm2](https://pm2.keymetrics.io/).

	Here are some of the monitors you should implement for the application.
	
	- CPU Usage
	- Memory Usage
	- Disk Usage
	- Network Usage
	- Service Availability
	- Process Availability
	
	Monit comes with existing configurations for many services. You can find them in `/etc/monit/conf-available`. You can copy them (and modify if required) to `/etc/monit/conf-enabled` to enable them.
	
- [ ] Github Actions
	GitHub Actions is a workflow automation tool provided by GitHub that can be used to automate various tasks in the app development process.
	  ^3a07ad
 ^cac5f7
- [ ] <u><b>Checkpoint: CI/CD </b></u>
	Now that you have the infrastructure setup, it's time to automate the deployment process. This is where CI / CD comes in. If you don't know what CI/CD are, you should watch [DevOps CI/CD Explained in 100 Seconds](https://www.youtube.com/watch?v=scEDHsr3APg).
	The next step at this point is to implement CI/CD for your application using GitHub actions. Setup a GitHub action that, whenever you push to master, will automatically:
	- Run your tests (ignore this step if you haven't learnt it yet)
	- Deploy your application to AWS
	
	but whatever it is that you choose to work on, make sure to collaborate using different     branches, commits etc. it's extremely satisfying to have an error-less version control
	 ^bd0685
- [ ] Ansible
	Ansible is an open-source configuration management, application deployment and provisioning tool that uses its own declarative language in YAML. Ansible is agentless, meaning you only need remote connections via SSH or Windows Remote Management via Powershell in order to function
	
	  ^66e42e
- [ ] <u><b>Checkpoint: Automation </b></u>
	Now that you have learnt ansible, you can use it to automate the deployment of your application.
	
	A task for you at this point would be to automate the steps that you manually performed earlier when setting up the EC2 instance i.e. SSH into the server, install Node.js, Git, PostgreSQL, Running the application etc. Write an ansible playbook that automates these and see if you can spin up a new EC2 instance without SSHing into it and manually installing all the dependencies.
	 ^246c1a
- [ ] Terraform
	Terraform is an extremely popular open source Infrastructure as Code (IaC) tool that can be used with many different cloud and service provider APIs. Terraform focuses on an immutable approach to infrastructure, with a terraform state file center to tracking the status of your real world infrastructure.
	 ^bdf742
- [ ] <u><b>Checkpoint: Infostructure </b></u>
	If you remember, earlier in the roadmap, you manually logged into the AWS console and had to setup the services. Now that you know terraform, go ahead and automate the process of creating the infrastructure for your application using terraform and with that your deployments will be fully automated i.e., you should have:
	
	- Infrastructure setup using terraform
	- Provisioning using Ansible
	- CI/CD using GitHub Actions
	- Monitoring using Monit
	
	And that is it! You have successfully completed the roadmap and are now a full-stack developer. Congratulations! 🎉 ^335557

