<p align="center">
  <img src="./assets/profile-header-ink-coral.svg" alt="EunHye Yoo · Linux Systems &amp; Platform Operations" width="100%" />
</p>

<p align="center"><a href="./README.md">한국어</a> · <a href="https://app.notion.com/p/3dd1b198732a8059b1b1f2f410f08dc6">Notion · Infrastructure Lab</a></p>

## Hi, I’m EunHye (Eloise) Yoo

I’m an **OS Technical Support Engineer** working with RHEL. I verify Linux installations and configurations, and use logs and settings to trace problems across networking, storage, and services. I document commands and verification results so another engineer can reproduce the work.

I’m building on my Linux experience to learn configuration automation and container and virtualization platform operations.

## Selected projects

### [OTTer Shield · Hybrid Infrastructure and AWS Deployment](https://github.com/team-blocks-lab/otter-shield)

I led a five-person team as project manager and worked on the Canada branch network, the Store application and its AWS deployment, and the intranet and streaming web applications and APIs.

- **Branch networking** — Segmented the network with Sophos UTM and configured an IPsec VPN. [Branch network and AWS notes](https://app.notion.com/p/3ff1b198732a81c19379cd1f5730afbe)
- **Store deployment** — Built and pushed images to ECR using GitHub Actions and deployed to EKS with Argo CD. Checked the image tag and rollout, then verified a simulated order over public HTTPS. [Deployment and order evidence](https://github.com/team-blocks-lab/otter-shield/blob/main/apps/m5-store/README.md)
- **Intranet API** — Implemented session login, post CRUD, and image attachments. In local tests, verified a 401 response for unauthenticated requests and checked database changes after creating, updating, and deleting posts. [API test report](https://github.com/team-blocks-lab/otter-shield/blob/main/apps/m1-intranet/docs/TEST_REPORT.md)
- **Video processing** — Implemented playback authorization and integrated Korean and English subtitles into the streaming application. [Application evidence](https://github.com/team-blocks-lab/otter-shield/blob/main/apps/README.md) · [Python and Gemini subtitle processing](https://github.com/team-blocks-lab/otter-shield/blob/main/apps/m3-ott/ai-service/README.md)

### [Linux 3-Tier · Server Separation and Connectivity](https://github.com/Eunhye-yoo/fullstack-integration-lab/blob/main/02-linux-3tier/README.md)

Deployed React, a Spring Boot API, and MySQL on separate Ubuntu VMs and configured NAT and DNAT on a dedicated Linux router. Restricted the application database account to connections from the API host and checked that browser CRUD requests produced the expected database changes. [Network setup and troubleshooting](https://app.notion.com/p/3ed1b198732a815091d2e0030512f175)

### [EduPOP · Data Management and Access Control Review](https://github.com/Eunhye-yoo/EduPOP)

Implemented class management, instructor and student assignments, and grade analytics using Spring Boot and MyBatis. Reviewed the source to compare where class endpoints enforce academy ownership. [Implementation and review](https://github.com/Eunhye-yoo/EduPOP/blob/main/docs/access-control-review.md)

## Certifications and exams

- Network Administrator Level 2
- Engineer Information Processing — written exam passed
- Linux Master Level 2 — first exam passed
