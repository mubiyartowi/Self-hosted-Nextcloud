# Self hosted Nextcloud on STB Server

## Overview
- This project was built to turn an unused Set Top Box (STB) into self hosted home server.
## Problem Statement
- Google Drive free 15GB storage is now too small because family photo sizes keep getting bigger over time.
- I wanted to avoid additional cost for cloud subscription.
- I wanted to build a proper portfolio project based on a real world case, nut just a dummy project.
## Goals
- Built a self hosted storage server that securely accessed remotely
- Eliminated the need for cloud subscription
## Architecture Overview
![High Level Diagram](../Diagram/HighLevelArsitekturDiagram.png)

This system is use a Set Top Box (STB) running Armbian OS as a self hosted home server.
Remote access to this server from outside local network use Tailscale, so only authorized devices in the Tailscale network can access the server remotely.
The Nextcloud service is deployed on a Docker container.
An external HDD is used as the main storage for Nextcloud data.
## Deployment Design
![Deployment Diagram](../Diagram/DeploymentDiagram.png)

Tailscale for client connections is installed on the Armbian OS.
Nextcloud is deployed inside a Docker container with port 8080 exposed.
Persistent storage uses an external HDD mounted on the host OS and mapped into the container using Docker volumes.
## Technical Decisions
- Using Set Top Box (STB) as a low budget server.
- Using Docker to isolate each service or application running on the server, so if one service break, it will not affect the others
- Using Tailscale because it is very easy to install and does not require NAT or port forwarding configuration on the router, only Tailscale credential are needed.
- Using an external HDD as the main storage for Nextcloud data.
## Challenges & Troubleshooting
- Reinstalling Armbian on the Set Top Box (STB) is the biggest challange and required several troubleshooting step : 
  1. Tried booting STB from an SD card, but it failed because SD card was not detected.
  2. Tried flash the firmware Using USB Burning Tool also failed, STB was not detected by laptop.
  3. The final method was using UART serial access. I bought UART cable and modified it, because the cable was female to female, so one side has to be adjusted to male connectors to work properly.
- Using Docker also challange because i had never used it before.
## Lessons Learned
- Learned how Docker containers works.
- Learned that an external HDD mounted on the host OS needs to be mapped into Docker containers before use.
- Learned that different types of diagram in technical document have different purpose and meaning.
## Future Improvements
- Prepare for backup external HDD.
- Prepare for automate backup and synchronization for Nextcloud data.
- Learn and deploy self hosted automation tools such as n8n. 
- Improve server monitoring and security.
