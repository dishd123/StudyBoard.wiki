# CS651 Project 1 Part 2: StudyBoard on AWS EC2 with Docker

StudyBoard is the website of our group's startup idea: a computer vision and machine learning product that turns photos of class whiteboards and notes into readable notes, flashcards and a study tutor. Part 1 built the site. Part 2, this repository, runs the whole site inside one Docker container on an Amazon EC2 server.

| Item | Value |
| --- | --- |
| Live site | http://studyboard.tech/ |
| Backup address | http://23.21.105.57/ (the server's Elastic IP) |
| YouTube video | VIDEO-LINK-PENDING |
| Repository | https://github.com/dishd123/CS651-Project-1-Part2 |
| Course | CS651 Web Systems, CSU East Bay, Fall 2026 |
| Group | Huda Joad (Part 1, the website), Disha Deshmukh (Part 2 and Part 3), Venkatesh Katta, Ndeye Traore |

The server runs in an AWS Academy Learner Lab. The lab stops the server whenever no lab session is open (a session lasts 4 hours), so the site loads only while a session is running. The screenshots on these pages and the video show it running. The site is plain HTTP: type `http://` in front of the address, and if Chrome says the connection is not secure, choose Continue to site.

## Wiki pages

| Page | What it covers |
| --- | --- |
| [[Docker Creation]] | How the Docker image is built, pushed to Amazon ECR and run on EC2, with screenshots of every step, of the AWS consoles, and of every page of the deployed site |
| [[Special Issues]] | Special Issue 1 (what happens when an instance stops, AMIs, costs) and Special Issue 2 (reboot and IP addresses, Elastic IP, DNS, fees, Learner Lab). The PDF is linked at the top of the page |
| [[YouTube Link]] | The video of the Docker creation, the deployment and the running site |

## How it fits together

```
 Laptop (MacBook Air, Apple chip)           AWS us-east-1 (Learner Lab)
 +--------------------------------+         +------------------------------------+
 | repo CS651-Project-1-Part2     |  push   | ECR repository project1-part2      |
 | docker build -> image 1.0      | ------> |   tag 1.0, linux/arm64, immutable  |
 |   (linux/arm64)                |         +-----------------+------------------+
 +--------------------------------+                           | docker pull
                                            +-----------------v------------------+
 Browser                                    | EC2 project1-part2-web             |
 http://studyboard.tech/                    |   t4g.small (Graviton, arm64)      |
   |                                        |   Amazon Linux 2023                |
   | DNS at get.tech:                       |   Elastic IP 23.21.105.57          |
   | A record -> 23.21.105.57               |   security group: ports 22, 80     |
   +--------------- port 80 --------------> |   Docker                           |
                                            |     container "project1"           |
                                            |       Apache httpd 2.4.69 + site   |
                                            +------------------------------------+
```

1. On the laptop, `docker build` runs the Vite build of the React pages and packs the finished site together with Apache into one image.
2. The image is pushed to a private Amazon ECR repository.
3. The EC2 server pulls the image from ECR and runs it as the container `project1`, with port 80 open to the internet.
4. The Elastic IP keeps the server's address fixed, and the domain's DNS A record points `studyboard.tech` at it.

## What is in the repository

| Path | What it holds |
| --- | --- |
| `DockerContainer/` | `Dockerfile`, `httpd.conf`, and a README with the build and deploy steps |
| `index.html`, `about.html`, `contact.html` | The Home, About and Contact pages |
| `app/`, `login/` | The App page and the Sign In page. Each HTML file is an empty shell that loads a React entry point from `src/` |
| `src/` | The React source: the App page (`src/app/`), the Sign In page (`src/login/`) and the shared menu `SiteNav.jsx` |
| `css/site.css`, `js/site.js` | The site's styles, and the shared menu, footer and contact form script for the plain HTML pages |
| `public/images/` | The photos used on the pages |
| `docs/Special-Issues.pdf` | The answers to Special Issues 1 and 2 |

AI use: Claude (Anthropic), ChatGPT (OpenAI) and GitHub Copilot helped plan the deployment steps, work through code and commands, check AWS prices and limits, and draft and edit this documentation. I, Disha Deshmukh, ran every command, made every console change and took every screenshot.
