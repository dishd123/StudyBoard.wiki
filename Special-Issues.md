# Special Issues

The answers as a PDF: [Special-Issues.pdf](https://github.com/dishd123/CS651-Project-1-Part2/blob/main/docs/Special-Issues.pdf). This page has the same answers, with the screenshots at full size.

CS651 Web Systems, CSU East Bay, Fall 2026. Project 1 Part 2. Group: Huda Joad (Part 1), Disha Deshmukh (Part 2 and Part 3), Venkatesh Katta, Ndeye Traore. I, Disha Deshmukh, ran the experiments below on 2026-10-04, on the server `project1-part2-web` (`i-0562b509c23f0dfce`, t4g.small, Amazon Linux 2023) in our AWS Academy Learner Lab account, region us-east-1.

Times from the EC2 console are Pacific Daylight Time (PDT). Times printed on the server are UTC, which is PDT plus 7 hours.

## Special Issue 1: what happens when an instance stops running

### The short answer

Our server is EBS-backed: its disk is an 8 GiB EBS volume, a network disk that exists separately from the server. So stopping the server does not lose the files on its disk. A stop loses what is in memory, any instance store (temporary local disk; a t4g.small has none), and the public IP address. The data is lost when the server is terminated, because the root volume is deleted together with it by default.

To protect against that, the server can be frozen as an AMI (Amazon Machine Image). An AMI is a snapshot of the disk plus what is needed to boot it. AWS keeps the snapshot in Amazon S3 storage that it manages for us. From an AMI the server can be launched again (reinstated) or launched any number of times (duplicated). Below, I froze our server as an AMI and launched a copy from it; reinstating after a termination is the same launch. Storing the AMI as a file in our own S3 bucket was refused by an AWS Academy service control policy, and exporting it as a VM failed because the lab cannot create the IAM role it needs; the errors are shown below.

| What | Reboot | Stop, then start | Terminate |
| --- | --- | --- | --- |
| Memory (RAM) | Lost | Lost | Lost |
| Files on the EBS root volume | Kept | Kept | Deleted with the server (Delete on termination: yes) |
| Instance store disks (none on t4g.small) | Kept | Lost | Lost |
| Public IPv4 and public DNS name | Kept | Replaced by new ones | Released |
| Private IPv4 | Kept | Kept | Released |
| Elastic IP | Stays attached | Stays attached | Detached, but still allocated to the account and still billed |
| Our Docker container | Started again by Docker | Started again by Docker | Gone |
| Billing | Continues as before | No server charge while stopped; the disk and an Elastic IP are still billed | Stops; an Elastic IP is billed until released |

A shutdown from inside the server (`sudo shutdown -h now`) follows the instance's shutdown behavior setting: Stop by default, or Terminate if that setting is changed to Terminate, at launch or later under Actions, Instance settings, Change shutdown behavior.

### Experiment 1: what a reboot and a stop keep

I left one file on the disk and one in memory. `/dev/shm` is a folder held in RAM.

```
[ec2-user@ip-172-31-38-234 ~]$ echo "Special Issue 1 test file, written $(date)" > ~/si1-marker.txt
[ec2-user@ip-172-31-38-234 ~]$ echo "in memory only" > /dev/shm/ram-marker.txt
[ec2-user@ip-172-31-38-234 ~]$ cat ~/si1-marker.txt /dev/shm/ram-marker.txt
Special Issue 1 test file, written Sun Oct  4 20:35:04 UTC 2026
in memory only
[ec2-user@ip-172-31-38-234 ~]$ uptime -s
2026-10-04 19:14:47
[ec2-user@ip-172-31-38-234 ~]$ lsblk
NAME          MAJ:MIN RM SIZE RO TYPE MOUNTPOINTS
nvme0n1       259:0    0   8G  0 disk
|-nvme0n1p1   259:1    0   8G  0 part /
`-nvme0n1p128 259:2    0  10M  0 part /boot/efi
```

`uptime -s` is the time the server booted. `lsblk` shows a single disk, the 8 GiB EBS volume, and no instance store.

After a reboot from the console (Instance state, Reboot instance), I ran `uptime -s`, `cat ~/si1-marker.txt`, `cat /dev/shm/ram-marker.txt` and `docker ps`:

```
2026-10-04 20:36:36
Special Issue 1 test file, written Sun Oct  4 20:35:04 UTC 2026
cat: /dev/shm/ram-marker.txt: No such file or directory
CONTAINER ID   IMAGE                                                             COMMAND              CREATED          STATUS         PORTS                               NAMES
6aea685688f0   098209006210.dkr.ecr.us-east-1.amazonaws.com/project1-part2:1.0   "httpd-foreground"   20 minutes ago   Up 7 minutes   0.0.0.0:80->80/tcp, :::80->80/tcp   project1
```

After a stop and a start (Instance state, Stop instance, then Start instance), the same four commands:

```
2026-10-04 20:49:50
Special Issue 1 test file, written Sun Oct  4 20:35:04 UTC 2026
cat: /dev/shm/ram-marker.txt: No such file or directory
CONTAINER ID   IMAGE                                                             COMMAND              CREATED          STATUS         PORTS                               NAMES
6aea685688f0   098209006210.dkr.ecr.us-east-1.amazonaws.com/project1-part2:1.0   "httpd-foreground"   31 minutes ago   Up 6 minutes   0.0.0.0:80->80/tcp, :::80->80/tcp   project1
```

| Check | Before | After the reboot | After the stop and start |
| --- | --- | --- | --- |
| Boot time (`uptime -s`, UTC) | 19:14:47 | 20:36:36, a new boot | 20:49:50, a new boot |
| File on the disk | Written at 20:35:04 | Still there | Still there |
| File in memory | Written | Gone | Gone |
| Container `project1` | Up | Up again by itself | Up again by itself |

So a reboot and a stop both clear memory but keep the disk. The site came back both times without any work, because Docker is enabled at boot and the container has the restart policy `unless-stopped`. The IP address is a different story; see Special Issue 2.

### Experiment 2: what the Learner Lab does when a session ends

Pressing End Lab, or the 4-hour session timer running out, stops our server. After End Lab, the site did not load:

[[/images/p2-41-ll-site-down.png|alt=studyboard.tech took too long to respond after End Lab]]

When I started the next session, the Learner Lab started the server again by itself: it was Running, with its status checks still initializing, and the console shows its launch time as 2:49:48 PM PDT, at the start of that session.

[[/images/p2-42-ll-next-session.png|alt=EC2 Instances list at the start of the next session: project1-part2-web Running]]

The Elastic IP from Special Issue 2 was still attached, and the site loaded at `studyboard.tech` with no work from me:

[[/images/p2-43-ll-eip-kept.png|alt=Instance details with Elastic IP 23.21.105.57 next to the site loading at studyboard.tech]]

### Freezing the server as an AMI

EC2, Instances, select the server, Actions, Image and templates, Create image. Name `project1-part2-ami-v1`. Reboot instance stays ticked: EC2 then restarts the server so the disk is in a consistent state while the snapshot is taken.

[[/images/p2-45-si1-create-image.png|alt=Create image form for project1-part2-web, image name project1-part2-ami-v1, Reboot instance ticked]]

The AMI `ami-0b4fcebd42caf3dc8` was Available about 5 minutes later. Its details show architecture arm64 and one block device, the snapshot `snap-0a9884248e0c0b2e3` of the 8 GiB gp3 root volume.

[[/images/p2-46-si1-ami-available.png|alt=AMI project1-part2-ami-v1, ami-0b4fcebd42caf3dc8, Status Available]]

The snapshot: its full size is 2.28 GiB, although the volume is 8 GiB, because a snapshot stores only the blocks that hold data. That is also the size that is billed.

[[/images/p2-47-si1-snapshot.png|alt=Snapshot snap-0a9884248e0c0b2e3, full snapshot size 2.28 GiB, volume size 8 GiB, Created by CreateImage]]

### Duplicating the server from the AMI, and how to reinstate it

AMIs, select `project1-part2-ami-v1`, Launch instance from AMI: name `project1-part2-copy`, type t4g.small, key pair `ec2-key-v1`, the same security group. The copy (`i-0c6cad566e3b17119`) was Running with its own public IP, `54.89.101.23`, and the AMI ID `ami-0b4fcebd42caf3dc8`.

[[/images/p2-48-si1-copy-running.png|alt=Instance summary for project1-part2-copy, AMI ami-0b4fcebd42caf3dc8, public IP 54.89.101.23]]

The site ran on the copy at once, with no setup at all:

[[/images/p2-49-si1-copy-site.png|alt=StudyBoard home page at http://54.89.101.23/ on the copy]]

On the copy, the disk file from Experiment 1 was there, and the container was running. Docker, the image and the container all came with the disk:

```
[ec2-user@ip-172-31-46-65 ~]$ cat ~/si1-marker.txt
Special Issue 1 test file, written Sun Oct  4 20:35:04 UTC 2026
[ec2-user@ip-172-31-46-65 ~]$ docker ps
CONTAINER ID   IMAGE                                                             COMMAND              CREATED       STATUS         PORTS                               NAMES
6aea685688f0   098209006210.dkr.ecr.us-east-1.amazonaws.com/project1-part2:1.0   "httpd-foreground"   2 hours ago   Up 3 minutes   0.0.0.0:80->80/tcp, :::80->80/tcp   project1
```

Then I terminated the copy, never the original. While it was shutting down, its Storage tab still showed its own root volume, `vol-06bbf78bd883077a8`, In-use and Attached:

[[/images/p2-50-si1-copy-storage.png|alt=Copy shutting down; Storage tab with root volume vol-06bbf78bd883077a8 still attached]]

A minute later, the volume no longer existed. This is the data loss on termination:

[[/images/p2-51-si1-volume-gone.png|alt=Volumes search for vol-06bbf78bd883077a8: No matching volumes found]]

The AMI is still Available, so the server can be launched again from it at any time. Reinstating after a termination works the same way as the copy: launch from the AMI, then move the Elastic IP to the new server so the address stays the same.

### Storing the AMI as a file in our own S3 bucket: refused in the Learner Lab

EC2 can also copy an AMI into an S3 bucket we own, as one file, and later restore a new AMI from that file. This only works from the CLI:

```
aws ec2 create-store-image-task --image-id <AMI ID> --bucket <bucket> --region us-east-1
aws ec2 describe-store-image-tasks --image-ids <AMI ID> --region us-east-1
aws ec2 create-restore-image-task --bucket <bucket> --object-key <AMI ID>.bin --name <new AMI name> --region us-east-1
```

In our account, the first command is refused:

```
aws ec2 create-store-image-task --image-id ami-0eb45f74aa8a20238 --bucket cs651-p1-ami-store-098209006210 --region us-east-1

An error occurred (UnauthorizedOperation) when calling the CreateStoreImageTask operation: You are not
authorized to perform this operation. User: arn:aws:sts::098209006210:assumed-role/voclabs/user5457238=...
is not authorized to perform: ec2:CreateStoreImageTask on resource: arn:aws:ec2:us-east-1::image/ami-0eb45f74aa8a20238
with an explicit deny in a service control policy: arn:aws:organizations::232311317346:policy/o-hft27evq6q/
service_control_policy/p-9fbosisc. Encoded authorization failure message: ...
```

[[/images/p2-52-si1-store-error.png|alt=create-store-image-task refused: UnauthorizedOperation, explicit deny in a service control policy]]

A service control policy is an AWS Organizations policy that AWS Academy sets above our account. An explicit deny in it overrides every permission inside the account, so this cannot be changed from inside the lab. This run named `ami-0eb45f74aa8a20238`, the Amazon Linux base image our server was launched from, not our own AMI `ami-0b4fcebd42caf3dc8`. The refusal is a permission denial from the service control policy, not a problem with the image; I did not repeat the test with our own AMI. With no stored file, the restore step cannot be tried either.

### Exporting the AMI as a VM image: refused in the Learner Lab

The page the assignment links, "Exporting EC2 instances", now opens the VM Import/Export guide, which writes an instance (as OVA, VMDK or VHD) or an AMI (as VMDK, VHD or RAW) to S3 as a virtual machine file for VMware, Hyper-V or Xen. I tried the AMI export:

```
aws ec2 export-image --image-id ami-0eb45f74aa8a20238 --disk-image-format VMDK --s3-export-location S3Bucket=cs651-p1-ami-store-098209006210,S3Prefix=vm-export/ --region us-east-1

An error occurred (InvalidParameter) when calling the ExportImage operation: You are not authorized to perform
iam:PassRole on resource: arn:aws:iam::098209006210:role/vmimport. Ensure your IAM policy grants iam:PassRole for the role.
```

[[/images/p2-54-si1-vm-export.png|alt=export-image refused: not authorized to perform iam:PassRole on role vmimport]]

Exporting the AMI with `export-image` needs a service role named `vmimport` that the user creates, and Learner Lab users cannot create IAM roles, so the call fails on `iam:PassRole`. Exporting the instance itself (`create-instance-export-task`) needs no such role, only an S3 bucket that grants write access to the AWS export service; I did not try it. So in this lab the AMI itself, with its snapshot kept by AWS in S3, is the way to freeze the server.

### Other ways to avoid losing data

- Keep the data on EBS, never on instance store, and stop rather than terminate.
- Set Delete on termination to No for a volume that must outlive the server.
- Turn on termination protection, so a wrong click cannot terminate the server.
- Take snapshots or AMIs on a schedule with Amazon Data Lifecycle Manager.
- Hibernate instead of stop, which saves memory to the EBS disk too. It must be enabled at launch and needs an encrypted root volume; our server was launched without it (Stop-hibernate behavior: Disabled).
- Keep the server rebuildable. Our server holds nothing that is not stored elsewhere: the code is in GitHub, the image is in ECR, and the launch template's user data installs Docker. A new server from the launch template needs only the session credentials, the ECR login, the pull and the `docker run` in [[Docker Creation]], Step 5; a server launched from our AMI needs no setup at all.

### The costs

Prices for us-east-1, Linux, on demand. In the Learner Lab these are charged to the class's $50 lab budget, not to a card, and the console's Free tier label does not apply.

| Item | Price | For our server |
| --- | --- | --- |
| t4g.small server, running | $0.0168 an hour (shown in the launch console) | $0.40 a day; $12.26 for a 730-hour month. Nothing while stopped |
| EBS gp3 root volume | $0.08 per GB-month, charged running or stopped | 8 GiB: $0.64 a month, until the volume is deleted |
| AMI snapshot | $0.05 per GB-month, only for the data stored | 2.28 GiB: about $0.11 a month, until the AMI is deregistered and the snapshot deleted |
| Elastic IP | $0.005 an hour, attached or idle, server running or stopped | $0.12 a day; $3.65 for a 730-hour month |
| Image in ECR | $0.10 per GB-month | 25.62 MB: under 1 cent a month. Pulls to EC2 in the same region are free |
| The copy server | Same hourly price, billed per second | It ran for a few minutes: under 1 cent |
| Creating an AMI, launching from it, terminating | No charge for the action itself | Only the storage and running time above |
| AMI stored in our own S3 bucket (blocked here) | No task fee; S3 Standard $0.023 per GB-month, plus a few cents of EBS direct API reads | About $0.05 a month for a file of at most 2.28 GB |
| VM export (blocked here) | The service is free; the VM file is billed as S3 storage | About $0.05 a month for a file of that size |

What it adds up to for one month:

| Situation | Monthly cost |
| --- | --- |
| Server running all month, with the Elastic IP, its disk and the AMI | 12.26 + 0.64 + 3.65 + 0.11 = about $16.66 |
| Server stopped all month, with the Elastic IP kept | 0.64 + 3.65 + 0.11 = about $4.40 |
| Server terminated and the Elastic IP released, only the AMI kept | about $0.11 |

So freezing the server as an AMI costs about 11 cents a month, while keeping it stopped costs about $4.40 a month, mostly for the Elastic IP. The whole Part 2 build so far used about $0.10 of the lab budget: it read $0.1 before I created anything, and $0.2 at the start of the second session (the display can lag by up to 8 hours).

[[/images/p2-44-ll-budget.png|alt=Learner Lab top bar: Used $0.2 of $50]]

## Special Issue 2: what happens when you reboot an instance, and what can you do

### The short answer

A reboot does not change the IP address. A stop and start does: when the server stops, EC2 releases its public IPv4 address and public DNS name, and the start gives it new ones. In the Learner Lab this happens at the end of every session, because the lab stops the server, so the address would change every session. A published URL therefore needs an address that does not change. I used an Elastic IP, a fixed public IP that stays with the server through reboots, stops and starts, plus a domain name, `studyboard.tech`, whose DNS A record points to it. Both work in our Learner Lab. Route 53, AWS's own DNS service, is not available in our class account, so the DNS record lives at the domain's registrar.

### What changed, step by step

| Step | Public IPv4 | Public DNS | Private IPv4 | Screenshot |
| --- | --- | --- | --- | --- |
| Launched | 3.92.243.21 | ec2-3-92-243-21.compute-1.amazonaws.com | 172.31.38.234 | p2-09, on the Docker Creation wiki page |
| After a reboot | 3.92.243.21, the same | the same | the same | p2-14 |
| Stopped | none | none | 172.31.38.234 | p2-15 |
| Old address, server stopped | the browser times out | | | p2-16 |
| Started again | 52.54.172.162, new | ec2-52-54-172-162.compute-1.amazonaws.com, new | 172.31.38.234, the same | p2-17, p2-18 |
| Elastic IP attached, then stopped and started | 23.21.105.57, kept | ec2-23-21-105-57.compute-1.amazonaws.com | 172.31.38.234 | p2-21, p2-22 |
| Next Learner Lab session | 23.21.105.57, kept | the same | the same | p2-42, p2-43 |

After the reboot, the address is unchanged:

[[/images/p2-14-si2-after-reboot.png|alt=Instance details after the reboot: public IPv4 still 3.92.243.21]]

Stopped: the public IPv4 address and public DNS name are empty. The state transition reason records the stop at 20:47:10 UTC.

[[/images/p2-15-si2-stopped.png|alt=Instance details, state Stopped, no public IPv4 address]]

The old address no longer reaches anything:

[[/images/p2-16-si2-old-ip-fails.png|alt=3.92.243.21 took too long to respond, ERR_CONNECTION_TIMED_OUT]]

Started again: a new public IPv4, `52.54.172.162`, and a new public DNS name. The private IPv4 is unchanged.

[[/images/p2-17-si2-new-ip.png|alt=Instance details after start: public IPv4 52.54.172.162]]

The site works again, but only at the new address, which every visitor would have to be told:

[[/images/p2-18-si2-site-new-ip.png|alt=StudyBoard home page at http://52.54.172.162/]]

### Options for publishing the URL

| Option | How it works | Cost | In our Learner Lab |
| --- | --- | --- | --- |
| Elastic IP | A fixed public IPv4 that stays allocated to the account until released, and stays attached through reboot, stop and start | $0.005 an hour, attached or idle, server running or stopped: about $3.65 a month | Yes. Used |
| Domain name with a DNS A record | Visitors type a name; DNS turns it into the Elastic IP | .TECH domain from get.tech: free for the first year (until Oct 4, 2027), then $29.99 a year to renew. DNS records are included | Yes. Used, with DNS at the registrar, outside AWS |
| Route 53 | AWS's DNS service: hosted zones and records, and domain registration | $0.50 a month per hosted zone, $0.40 per million queries; a .com domain $16 a year | Not available in our class account |
| EC2 public DNS name | `ec2-a-b-c-d.compute-1.amazonaws.com` | No charge for the name; the auto-assigned public IPv4 behind it is $0.005 an hour while the server runs | Available, but it is built from the IP, so it changes with the IP unless an Elastic IP is attached |
| Update DNS at every boot (dynamic DNS) | A script on the server writes its new IP into the DNS record after each start | Free to low for the DNS updates, which need a DNS provider with an API; the auto-assigned public IPv4 is $0.005 an hour while the server runs | Possible, but more moving parts, and the name is wrong until DNS catches up after each start |
| Load balancer | A stable DNS name in front of one or more servers | Application Load Balancer about $16.43 a month plus usage, plus its public IPv4 addresses; bills around the clock | Not used |
| No server: S3 static website hosting | The bucket's website address never changes | Cents a month for a site this size | Yes. That is Part 3 |

Older guides say an Elastic IP is free while it is attached to a running server. That changed on February 1, 2024: AWS now charges $0.005 an hour for every public IPv4 address, including the address a running server gets automatically and an Elastic IP, attached or not. A reboot is free; a stop ends the server's hourly charge but not the Elastic IP's.

### What I did

The Elastic IP `23.21.105.57` was already allocated in our account, named `studyboard.tech`, so I reused it. I associated it with the server through EC2, Network and Security, Elastic IPs, Actions, Associate Elastic IP address, instance `project1-part2-web`. The Elastic IP list after the association:

[[/images/p2-19-si2-eip-list.png|alt=Elastic IP addresses list: 23.21.105.57 named studyboard.tech]]

Its Summary shows the server (`i-0562b509c23f0dfce`, private IP `172.31.38.234`):

[[/images/p2-20-si2-eip-associated.png|alt=Elastic IP 23.21.105.57 associated with instance i-0562b509c23f0dfce]]

Then I stopped and started the server again. This time the public IPv4 stayed `23.21.105.57`, shown under Elastic IP addresses too, and the public DNS name changed to match it:

[[/images/p2-21-si2-eip-after-restart.png|alt=Instance details after stop and start with the Elastic IP: public IPv4 23.21.105.57]]

The site at the public DNS name that now matches the Elastic IP:

[[/images/p2-22-si2-site-public-dns.png|alt=StudyBoard at http://ec2-23-21-105-57.compute-1.amazonaws.com/]]

The domain `studyboard.tech` was registered at .TECH Domains (get.tech), free for the first year; it expires on Oct 4, 2027 and then renews at $29.99 a year. In its DNS settings there is one A record, host `@`, value `23.21.105.57`, TTL Auto, and no AAAA (IPv6) record:

[[/images/p2-23-si2-tech-dns-record.png|alt=get.tech DNS records for studyboard.tech: A record @ to 23.21.105.57]]

The check from the laptop. `dig` and `nslookup` return the Elastic IP, the AAAA query returns nothing, and `curl` gets `200 OK` from Apache:

```
ssh-keygen -R 23.21.105.57
dig +short studyboard.tech
dig +short AAAA studyboard.tech
nslookup studyboard.tech
curl -I http://studyboard.tech/
```

[[/images/p2-24-si2-dig.png|alt=dig and nslookup return 23.21.105.57; curl returns HTTP/1.1 200 OK from Apache/2.4.69]]

`ssh-keygen -R` removes the old server key stored for this address on the laptop; the address had belonged to an earlier test server, so without it `ssh` would refuse to connect.

The site at the domain:

[[/images/p2-25-si2-site-domain.png|alt=StudyBoard home page at http://studyboard.tech/]]

### Fees

| Item | Fee |
| --- | --- |
| Reboot | Free. It does not start a new billing period |
| Stop and start | The server is not charged while stopped; each start is billed at least one minute. The disk is still billed |
| Auto-assigned public IPv4 | $0.005 an hour while the server runs; released, and no longer billed, when it stops |
| Elastic IP | $0.005 an hour, about $0.12 a day, whether attached or idle, and while the server is stopped. Released addresses are not billed |
| Domain | `studyboard.tech`: free for the first year at get.tech (until Oct 4, 2027), then $29.99 a year to renew, about $2.50 a month. DNS records are included |
| Route 53, for comparison | $0.50 a month per hosted zone, $0.40 per million queries, .com $16 a year. Not available in our lab |
| Data sent to visitors | The first 100 GB a month are free across AWS, then $0.09 per GB |

### Can this be done in the Learner Lab environment?

Partly, and enough for a fixed public URL:

- Elastic IP: yes. Allocating, associating and keeping it work, and it stayed attached across End Lab and the next session (Experiment 2 above).
- A domain name: yes, with the DNS record at the registrar outside AWS, as for `studyboard.tech`.
- Route 53: no. It is not available in our class account, so neither a hosted zone nor a domain registration can be done inside the lab.
- The catch: the Learner Lab stops the server whenever no session is open. The address stays fixed, but the site answers only while a lab session is running (4 hours at a time). For a site that must be up all the time, the server needs a normal AWS account, or the site must not need a server at all, as with S3 in Part 3.
- The Elastic IP is charged to the lab budget even while the server is stopped between sessions, so it must be released when the project is over.

AI use: Claude (Anthropic), ChatGPT (OpenAI) and GitHub Copilot helped plan the experiments, work through code and commands, check AWS prices and limits, and draft and edit this documentation. I, Disha Deshmukh, ran every command, made every console change and took every screenshot.
