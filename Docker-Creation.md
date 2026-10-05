# Docker Creation

This page shows how the StudyBoard site is packaged as a Docker image, stored in Amazon ECR, and deployed on an Amazon EC2 server, with a screenshot of each step. All of it was done on 2026-10-04 in our AWS Academy Learner Lab account, in region us-east-1 (N. Virginia).

| Item | Value |
| --- | --- |
| Image | `project1-part2:1.0`, platform `linux/arm64`, 25.6 MB of compressed layers (118 MB on disk) |
| Registry | Amazon ECR private repository `project1-part2`, tag immutability on, scan on push on |
| Image URI | `098209006210.dkr.ecr.us-east-1.amazonaws.com/project1-part2:1.0` |
| Image digest | `sha256:e9c6da102fde235fb5aca66a5dce6a1392d4f0203afd810eb0224eee9b401279` |
| Server | EC2 instance `project1-part2-web` (`i-0562b509c23f0dfce`), t4g.small (AWS Graviton, arm64), Amazon Linux 2023 |
| Web server | Apache httpd 2.4.69, inside the container |
| Address | `http://studyboard.tech/`, on the Elastic IP `23.21.105.57` |

## Why Docker, and why Amazon ECR

The container holds all of the server software: Apache plus the built site. The EC2 server itself runs only Docker. Two parts of the frontend come from outside the image: every page loads Bootstrap 5.3.3's CSS and JavaScript from the jsDelivr CDN, and `css/site.css` loads the Space Grotesk and DM Sans fonts from Google Fonts, so the visitor's browser fetches those directly. Everything else (the HTML, the React bundles, `css/site.css`, `js/site.js` and the images) is served by Apache from the container. The same image ran on my laptop and on the server without any change.

I stored the image in Amazon ECR instead of Docker Hub:

- It is a private registry in the same AWS account and region as the server, so the image is not public.
- Docker logs in to ECR with AWS credentials; no separate Docker Hub account is needed.
- Pulls from ECR to EC2 in the same region have no data transfer charge.
- With tag immutability on, a tag such as `1.0` always means exactly one image. ECR refuses to overwrite it, so every new build gets a new tag.

## The Docker files

The `Dockerfile` and `httpd.conf` in `DockerContainer/` came with the Part 1 site (Huda Joad), and I used them unchanged. For Part 2 I built the image from them, tested it on the laptop, pushed it to Amazon ECR and deployed it on EC2, as the steps below show.

### Dockerfile

```dockerfile
# Build the React entry points, then serve the complete static site with Apache.
FROM node:20-alpine AS frontend-build
WORKDIR /build
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

FROM httpd:2.4-alpine
COPY DockerContainer/httpd.conf /usr/local/apache2/conf/httpd.conf
COPY --from=frontend-build /build/dist/ /usr/local/apache2/htdocs/
EXPOSE 80
```

| Line | What it does |
| --- | --- |
| `FROM node:20-alpine AS frontend-build` | Stage 1 starts from Node.js 20 on Alpine Linux, a very small Linux. This stage only builds the site and is thrown away afterwards. |
| `WORKDIR /build` | Works in the folder `/build` inside the build stage. |
| `COPY package*.json ./` and `RUN npm install` | Copies the package list first and installs the packages. Docker caches this layer, so later builds skip the install unless the package list changes. |
| `COPY . .` | Copies the source code. `.dockerignore` keeps the laptop's `node_modules`, `dist` and `.git` out of the build. |
| `RUN npm run build` | Vite compiles the React pages (App and Sign In) into plain JavaScript files and writes the finished site into `dist/`. |
| `FROM httpd:2.4-alpine` | Stage 2, the image that ships, starts from the official Apache httpd 2.4 image. |
| `COPY DockerContainer/httpd.conf ...` | Replaces Apache's configuration file with ours. |
| `COPY --from=frontend-build /build/dist/ /usr/local/apache2/htdocs/` | Copies only the finished site into Apache's web folder. Node.js, the packages and the source code stay behind in stage 1, which keeps the image small. |
| `EXPOSE 80` | Documents that Apache listens on port 80. |

### httpd.conf

| Setting | What it does |
| --- | --- |
| `Listen 80` | Apache listens on port 80 inside the container. |
| `LoadModule ...` | Loads only the modules the site needs: the event MPM, access control, `dir` (index pages), `mime` (content types), `log_config` (logging), `unixd` and `rewrite`. |
| `DocumentRoot "/usr/local/apache2/htdocs"` | The folder Apache serves. The Dockerfile copies the site into it. |
| `Options -Indexes` | Apache never lists the files in a folder. |
| `DirectoryIndex index.html` | `/`, `/app/` and `/login/` each serve the `index.html` in that folder. |
| `RewriteRule ^/app$ /app/ [R=301,L]` and the same for `/login` | Adds the missing slash, so `/app` and `/login` also work. |
| `ErrorLog /proc/self/fd/2` and `CustomLog /proc/self/fd/1 combined` | Sends Apache's logs to the container's output, where `docker logs` shows them. |

### .dockerignore

```
node_modules
dist
.git
.venv
*.log
```

`node_modules` matters most: without it, `COPY . .` would copy the Mac's packages over the Linux ones installed in the image, and the build could fail.

## Step 1. Build the image on the laptop

```
docker build -f DockerContainer/Dockerfile -t project1-part2:1.0 .
```

The build finished in 2.3 seconds because Docker reused the cached layers of an earlier build; only the source copy, `npm run build` and the final copy ran again. The last lines show the image being exported and named `project1-part2:1.0`.

[[/images/p2-01-docker-build.png|alt=docker build output ending with naming to docker.io/library/project1-part2:1.0]]

Then I checked the image's size and platform:

```
docker images project1-part2
docker image inspect project1-part2:1.0 --format "{{.Os}}/{{.Architecture}}"
```

```
IMAGE                ID             DISK USAGE   CONTENT SIZE   EXTRA
project1-part2:1.0   e9c6da102fde        118MB         25.6MB
linux/arm64
```

Why `linux/arm64`: my MacBook Air has an Apple chip, which is an arm64 processor, so Docker builds arm64 images by default. Instead of cross-building for an Intel server under emulation, I chose an EC2 instance with the same architecture, t4g.small, which runs on AWS Graviton (arm64) processors. The image therefore runs natively on both machines. This image would not run on an x86 instance such as t3.micro; for one of those the build needs `--platform linux/amd64`.

## Step 2. Test it on the laptop

```
docker run -d --name project1-local -p 8080:80 project1-part2:1.0
docker ps
```

`-p 8080:80` sends the laptop's port 8080 to port 80 inside the container. The site opened at `http://localhost:8080`, with `docker ps` showing the container Up. On the left is the Sign In page's React code (`src/login/main.jsx`).

[[/images/p2-02-local-run.png|alt=The site at localhost:8080 next to the docker ps output]]

I checked all five pages, the menu on a narrow window, the Sign In forms and the App page before pushing, then removed the test container with `docker rm -f project1-local`.

## Step 3. Push the image to Amazon ECR

Create the repository, log Docker in to ECR, tag the image with the repository address, and push. On the laptop, with the Learner Lab credentials in `~/.aws/credentials`:

```
aws ecr create-repository --repository-name project1-part2 --region us-east-1 --image-tag-mutability IMMUTABLE --image-scanning-configuration scanOnPush=true
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 098209006210.dkr.ecr.us-east-1.amazonaws.com
docker tag project1-part2:1.0 098209006210.dkr.ecr.us-east-1.amazonaws.com/project1-part2:1.0
docker push 098209006210.dkr.ecr.us-east-1.amazonaws.com/project1-part2:1.0
```

Part of the `create-repository` output:

```
"repositoryUri": "098209006210.dkr.ecr.us-east-1.amazonaws.com/project1-part2",
"imageTagMutability": "IMMUTABLE",
"imageScanningConfiguration": { "scanOnPush": true },
"encryptionConfiguration": { "encryptionType": "AES256" }
```

The push ends with the tag and the digest. The same digest appears later when the server pulls the image, which proves the server runs exactly this build.

[[/images/p2-03-docker-push.png|alt=docker push output ending with 1.0: digest sha256:e9c6da10...]]

The ECR console lists the repository, its URI, tag immutability and encryption:

[[/images/p2-04-ecr-repository.png|alt=ECR private repositories list showing project1-part2, Immutable, AES-256]]

Inside the repository, one push shows as three entries. Tag `1.0` is an image index (a list of manifests). The untagged Image entry, 25.62 MB, is the arm64 image itself. The untagged Other entry, 0 MB, is a build attestation (a provenance record) that Docker Desktop attaches by default. All three belong to tag `1.0` and are harmless; building with `--provenance=false` would leave a single entry.

[[/images/p2-05-ecr-image.png|alt=ECR images list: tag 1.0 Image Index 25.62 MB, an untagged Image and an untagged Other entry]]

## Step 4. Launch the EC2 server

I launched the server from a launch template in our account, so the settings came from the template, and its user data script installed Docker on the first boot.

| Setting | Value |
| --- | --- |
| Name | `project1-part2-web` |
| AMI | Amazon Linux 2023, `al2023-ami-2023.12.20260918.0-kernel-6.18-arm64` (`ami-0eb45f74aa8a20238`), architecture arm64 |
| Instance type | t4g.small: AWS Graviton, 2 vCPU, 2 GiB memory, $0.0168 an hour for Linux on demand |
| Key pair | `ec2-key-v1` |
| Security group | `launch-wizard-1` (`sg-018c2423077e27db9`): inbound TCP 22 for SSH and TCP 80 for HTTP |
| Storage | One 8 GiB gp3 EBS root volume, deleted on termination |
| IAM role | None |
| User data | The script below |

```bash
#!/bin/bash
set -euxo pipefail

dnf install -y docker
systemctl enable --now docker
usermod -aG docker ec2-user
```

| Line | What it does |
| --- | --- |
| `set -euxo pipefail` | Stops at the first failing command and writes every command to the boot log, so a failure is easy to find. |
| `dnf install -y docker` | Installs Docker from Amazon Linux's own package repository. |
| `systemctl enable --now docker` | Starts Docker now and at every boot. This is what lets the container come back by itself after a reboot or a stop and start. |
| `usermod -aG docker ec2-user` | Lets `ec2-user` run `docker` without `sudo`. |

The assignment asks for a recent Ubuntu AMI. I used Amazon Linux 2023 (arm64) instead: our launch template was already built on it, with the user data above that installs Docker with one `dnf` command, and it comes with the AWS CLI that the ECR login on the server needs. The host matters little in this design: Apache and the site live inside the container and the host only runs Docker, so the same arm64 image would run unchanged on Ubuntu Server for arm64. There the user data would use `apt-get install -y docker.io`, and the login user would be `ubuntu` instead of `ec2-user`.

The AMI and the instance type. t4g.small carries the console's Free tier eligible label; in the Learner Lab its hours are paid from the lab budget:

[[/images/p2-06-ec2-launch-ami.png|alt=Launch from template: Amazon Linux 2023 arm64 AMI, t4g.small, key pair ec2-key-v1]]

The key pair, the network settings with the security group, and the 8 GiB gp3 root volume:

[[/images/p2-07-ec2-launch-network.png|alt=Launch form: instance type, key pair, security group launch-wizard-1, 8 GiB gp3 volume]]

The running server's Details tab: instance ID, public IPv4 `3.92.243.21`, public DNS, private IPv4 `172.31.38.234`, type t4g.small, and the AMI:

[[/images/p2-09-ec2-details.png|alt=EC2 instance summary for i-0562b509c23f0dfce, Running, t4g.small, public IP 3.92.243.21]]

The Security tab with the inbound rules for ports 80 and 22:

[[/images/p2-10-ec2-security.png|alt=Security tab: security group launch-wizard-1 with inbound rules for ports 80 and 22]]

## Step 5. Set up the server and run the container

Connect from the laptop:

```
ssh -i ~/.ssh/ec2-key-v1.pem ec2-user@3.92.243.21
```

What the server is:

```
[ec2-user@ip-172-31-38-234 ~]$ grep PRETTY_NAME /etc/os-release
PRETTY_NAME="Amazon Linux 2023.12.20260918"
[ec2-user@ip-172-31-38-234 ~]$ uname -m
aarch64
```

`aarch64` is Linux's name for arm64, the same architecture as the image.

The tools: Docker 25.0.14 from the user data, and the AWS CLI that comes with Amazon Linux.

[[/images/p2-11-ec2-tools.png|alt=docker --version, aws --version and aws sts get-caller-identity on the server]]

The server has no IAM role attached. For the ECR login on the server, the AWS CLI there used the same temporary Learner Lab session credentials as the laptop, which is why `aws sts get-caller-identity` shows the `voclabs` role. These are temporary credentials with a built-in expiry time. That does not affect the running site: the image is already on the server's disk, and Docker restarts the container from that copy at every boot. Pulling a new image later needs fresh credentials first. The alternative is the Learner Lab's ready-made `LabInstanceProfile`, which gives the server its own role so no credentials are copied onto it.

Before the ECR login, the session credentials from the Learner Lab's AWS Details have to be on the server, in `~/.aws/credentials` as on the laptop. Then pull the image and run it:

```
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 098209006210.dkr.ecr.us-east-1.amazonaws.com
docker pull 098209006210.dkr.ecr.us-east-1.amazonaws.com/project1-part2:1.0
docker run -d --name project1 --restart unless-stopped -p 80:80 098209006210.dkr.ecr.us-east-1.amazonaws.com/project1-part2:1.0
docker ps
curl -I http://localhost
docker exec project1 httpd -v
```

| Part of `docker run` | What it does |
| --- | --- |
| `-d` | Runs the container in the background. |
| `--name project1` | Names the container, so later commands can say `project1`. |
| `--restart unless-stopped` | Docker starts the container again after every reboot or stop and start, unless I stopped it myself. |
| `-p 80:80` | Traffic reaching the server on port 80 goes to port 80 inside the container, where Apache listens. |

What the output shows:

- `Login Succeeded`. The warning about the password being stored unencrypted is expected; it is a 12-hour ECR token.
- The pulled digest, `sha256:e9c6da10...401279`, is the same as the pushed one.
- `docker ps` shows `project1` Up, with `0.0.0.0:80->80/tcp`.
- `curl -I http://localhost` returns `HTTP/1.1 200 OK` and `Server: Apache/2.4.69 (Unix)`.
- `httpd -v`, run inside the container, prints Apache 2.4.69. Apache is in the container, not installed on the host.

[[/images/p2-12-ec2-docker-run.png|alt=docker login, pull, run, ps, curl -I and httpd -v on the server]]

## Step 6. The site at the server's public IP

The first test from the laptop's browser, at `http://3.92.243.21/`. Chrome marks it Not Secure because the site is plain HTTP.

[[/images/p2-13-site-first-ip.png|alt=StudyBoard home page at http://3.92.243.21/]]

## Step 7. A fixed address and a domain

A stop and start gives the server a new public IP, and the Learner Lab stops the server at the end of every session. So I attached the Elastic IP `23.21.105.57` to the server, and the domain `studyboard.tech` points at it through a DNS A record at its registrar, .TECH Domains (get.tech). The experiments, the other options and the fees are on [[Special Issues]].

The site at `http://studyboard.tech/`:

[[/images/p2-25-si2-site-domain.png|alt=StudyBoard home page at http://studyboard.tech/]]

## The deployed site

Every screenshot below was taken on the live server at `http://studyboard.tech/`, with the address bar visible.

| Page | Address | Built with |
| --- | --- | --- |
| Home | `http://studyboard.tech/` | HTML, CSS, Bootstrap, `js/site.js` |
| About | `http://studyboard.tech/about.html` | HTML, CSS, Bootstrap, `js/site.js` |
| Contact | `http://studyboard.tech/contact.html` | HTML, CSS, Bootstrap, `js/site.js` with a form handler |
| Sign In | `http://studyboard.tech/login/` | React; the HTML holds only an empty `div` |
| App | `http://studyboard.tech/app/` | React single page application |

### Home

[[/images/p2-31-site-home.png|alt=Home page at studyboard.tech]]

### About

[[/images/p2-32-site-about.png|alt=About page at studyboard.tech/about.html]]

### Contact

After Send message, JavaScript stops the normal form submission and shows the thank-you line under the button.

[[/images/p2-33-site-contact.png|alt=Contact page after Send message, with the thank-you line]]

### Sign In: the React forms

The page as it first loads: a login field, a password field, Sign in, and Create an account.

[[/images/p2-34-site-signin-start.png|alt=Sign In page with the login form]]

Create an account opens a second form to the right of the login form, with separate name, email, login and password fields and an Enter button:

[[/images/p2-35-site-signin-create.png|alt=Sign In page with the create account form beside the login form, filled in]]

Enter makes the second form disappear and leaves the login form with the new login and password filled in:

[[/images/p2-36-site-signin-filled.png|alt=Sign In page after Enter: only the login form, with testuser and the password filled in]]

How it works in React (`src/login/main.jsx`, visible in the Step 2 screenshot): the parent component `LoginApp` holds two pieces of state, `showAccount` (whether the second form is shown) and `credentials` (the login and password). `LoginForm` and `CreateAccountForm` receive them as props. On Enter, `CreateAccountForm` writes the new login and password into the parent's `credentials` and hides itself. Because the state lives in the parent, the values survive when the second form disappears, and `LoginForm` displays them. `SiteNav` is the shared menu component.

### App: the React single page application

The App page as it first loads, with the session list, the latest board, the review deck and the study tutor:

[[/images/p2-37-site-app.png|alt=App page at studyboard.tech/app/]]

Clicking the second session card, Web Systems: HTTP and APIs, moves the highlight to that card and changes the Latest board heading to HTTP and APIs. The selected session is React state, and both the card list and the board panel read it. The photo, its capture time and the regions badge stay the same for now.

[[/images/p2-38-site-app-interaction.png|alt=App page after clicking the second session card: the board panel now shows HTTP and APIs]]

### Bootstrap: the menu on a phone

At phone width, the Bootstrap navbar (`navbar-expand-lg`) collapses into a menu button below 992 pixels. Clicking the button opens the menu as a vertical list. This uses the Bootstrap 5.3.3 JavaScript bundle.

[[/images/p2-39-site-navbar-mobile.png|alt=Home page at phone width with the collapsed menu opened]]

### CSS and the box model

DevTools on one of the three feature cards on Home (`div.feature-card`): the Computed box model shows 32 pixels of padding (2rem) on every side inside a thin border, and no margin.

[[/images/p2-40-site-css-box-model.png|alt=DevTools Computed tab showing the box model of div.feature-card with padding 32]]

The design in `css/site.css`:

- CSS variables hold the color palette (ink, cream, mint, teal, orange), so every page uses the same colors.
- Headings use Space Grotesk and body text DM Sans. Heading sizes use `clamp()`, so they shrink smoothly on small screens.
- The box model shapes the cards and forms: padding, a thin border, rounded corners and a soft shadow, with `box-sizing: border-box` on every element.
- The feature cards sit in Bootstrap grid columns (`col-md-4`): three across on a wide screen, stacked on a phone. The Sign In card is a two-column CSS grid that becomes one column below 768 pixels.
- Media queries at 991 and 767 pixels adjust the spacing and stack the layouts for tablets and phones.

## The requests reach Apache in the container

On the server, `docker logs` shows Apache's log, one line per request:

```
[ec2-user@ip-172-31-38-234 ~]$ docker logs --tail 20 project1
combined
combined
combined
...
```

Every line is the literal word `combined`. `CustomLog ... combined` refers to a log format named combined, but our `httpd.conf` never defines it (Apache's default configuration does, with a `LogFormat` line), so Apache prints the word itself for each request. The fix is one line in `DockerContainer/httpd.conf`, above `CustomLog`:

```
LogFormat "%h %l %u %t \"%r\" %>s %b \"%{Referer}i\" \"%{User-Agent}i\"" combined
```

I have not applied it yet. With that line added and the image rebuilt under a new tag, each line would show the visitor's address, the time, the request, the status code and the size.

## Updating the site

Tags are immutable, so every change gets the next tag: 1.1, then 1.2. On the laptop:

```
docker build -f DockerContainer/Dockerfile -t project1-part2:1.1 .
docker tag project1-part2:1.1 098209006210.dkr.ecr.us-east-1.amazonaws.com/project1-part2:1.1
docker push 098209006210.dkr.ecr.us-east-1.amazonaws.com/project1-part2:1.1
```

On the server, after fresh session credentials are in place:

```
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 098209006210.dkr.ecr.us-east-1.amazonaws.com
docker pull 098209006210.dkr.ecr.us-east-1.amazonaws.com/project1-part2:1.1
docker rm -f project1
docker run -d --name project1 --restart unless-stopped -p 80:80 098209006210.dkr.ecr.us-east-1.amazonaws.com/project1-part2:1.1
```

## Problems and fixes

| Problem | Cause | Fix |
| --- | --- | --- |
| The old address stopped working after a stop and start | EC2 releases the public IPv4 when a server stops | An Elastic IP plus the domain ([[Special Issues]]) |
| Chrome marks the site Not Secure | The site is plain HTTP, with no TLS certificate | Expected for this project. HTTPS needs a certificate, for example through a load balancer or CloudFront with AWS Certificate Manager |
| ECR shows three entries for one tag | Docker Desktop attaches a build attestation | Harmless; `--provenance=false` avoids it |
| `docker logs` prints `combined` | `httpd.conf` names a log format it never defines | Not applied to tag 1.0 yet; the one-line `LogFormat` line above goes into the next tag |
| The temporary AWS credentials copied onto the server expire | The server has no IAM role and used session credentials | No effect on the running site; for updates, fresh credentials or `LabInstanceProfile` |
| Storing the AMI in S3 and exporting it as a VM were refused | Learner Lab account restrictions | Explained on [[Special Issues]] |

AI use: Claude (Anthropic), ChatGPT (OpenAI) and GitHub Copilot helped plan the deployment steps, work through code and commands, check AWS prices and limits, and draft and edit this documentation. I, Disha Deshmukh, ran every command, made every console change and took every screenshot.
