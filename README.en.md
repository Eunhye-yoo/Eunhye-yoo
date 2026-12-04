<p align="center">
  <img src="./assets/profile-header-ink-coral.svg" alt="EunHye Yoo · Linux Systems &amp; Platform Operations" width="100%" />
</p>

<p align="center"><a href="./README.md">한국어</a> · <a href="https://app.notion.com/p/3dd1b198732a8059b1b1f2f410f08dc6">Notion · Infrastructure Lab</a></p>

## Hi, I’m EunHye (Eloise) Yoo

I’m an **OS Technical Support Engineer** working with RHEL. I verify Linux installations and configurations, and use logs and settings to trace problems across networking, storage, and services. I document commands and verification results so another engineer can reproduce the work.

I’m building on my Linux experience to learn configuration automation and container and virtualization platform operations.

## Selected projects

### [OTTer Shield · Hybrid Infrastructure and AWS Deployment](https://github.com/team-blocks-lab/otter-shield)

<p>
  <img src="https://img.shields.io/badge/Sophos%20UTM-1B263B?style=flat-square&amp;logo=sophos&amp;logoColor=white" alt="Sophos UTM" height="24" />
  <img src="https://img.shields.io/badge/AWS-1B263B?style=flat-square&amp;logo=amazonwebservices&amp;logoColor=white" alt="AWS" height="24" />
  <img src="https://img.shields.io/badge/CloudFormation-415A77?style=flat-square" alt="CloudFormation" height="24" />
  <img src="https://img.shields.io/badge/EKS-415A77?style=flat-square&amp;logo=kubernetes&amp;logoColor=white" alt="EKS" height="24" />
  <img src="https://img.shields.io/badge/Linux-1B263B?style=flat-square&amp;logo=linux&amp;logoColor=white" alt="Linux" height="24" />
</p>

<p>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&amp;logo=openjdk&amp;logoColor=white" alt="Java" height="24" />
  <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&amp;logo=springboot&amp;logoColor=white" alt="Spring Boot" height="24" />
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&amp;logo=react&amp;logoColor=white" alt="React" height="24" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&amp;logo=mysql&amp;logoColor=white" alt="MySQL" height="24" />
  <img src="https://img.shields.io/badge/Postman-FF6C37?style=flat-square&amp;logo=postman&amp;logoColor=white" alt="Postman" height="24" />
</p>

I led a five-person team as project manager and worked on the Canada branch network, the Store application and its AWS deployment, and the intranet and streaming web applications and APIs.

- **Branch networking** — Segmented the network with Sophos UTM and configured an IPsec VPN. [Branch network and AWS notes](https://app.notion.com/p/3ff1b198732a81c19379cd1f5730afbe)
- **Store deployment** — Built and pushed images to ECR using GitHub Actions and deployed to EKS with Argo CD. Checked the image tag and rollout, then verified a simulated order over public HTTPS. [Deployment and order evidence](https://github.com/team-blocks-lab/otter-shield/blob/main/apps/m5-store/README.md)
- **Intranet API** — Implemented session login, post CRUD, and image attachments. In local tests, verified a 401 response for unauthenticated requests and checked database changes after creating, updating, and deleting posts. [API test report](https://github.com/team-blocks-lab/otter-shield/blob/main/apps/m1-intranet/docs/TEST_REPORT.md)
- **Video processing** — Implemented playback authorization and integrated Korean and English subtitles into the streaming application. [Application evidence](https://github.com/team-blocks-lab/otter-shield/blob/main/apps/README.md) · [Python and Gemini subtitle processing](https://github.com/team-blocks-lab/otter-shield/blob/main/apps/m3-ott/ai-service/README.md)

### [Linux 3-Tier · Server Separation and Connectivity](https://github.com/Eunhye-yoo/fullstack-integration-lab/blob/main/02-linux-3tier/README.md)

<p>
  <img src="https://img.shields.io/badge/Linux-1B263B?style=flat-square&amp;logo=linux&amp;logoColor=white" alt="Linux" height="24" />
  <img src="https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&amp;logo=ubuntu&amp;logoColor=white" alt="Ubuntu" height="24" />
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&amp;logo=react&amp;logoColor=white" alt="React" height="24" />
  <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&amp;logo=springboot&amp;logoColor=white" alt="Spring Boot" height="24" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&amp;logo=mysql&amp;logoColor=white" alt="MySQL" height="24" />
</p>

Deployed React, a Spring Boot API, and MySQL on separate Ubuntu VMs and configured NAT and DNAT on a dedicated Linux router. Restricted the application database account to connections from the API host and checked that browser CRUD requests produced the expected database changes. [Network setup and troubleshooting](https://app.notion.com/p/3ed1b198732a815091d2e0030512f175)

### [EduPOP · Data Management and Access Control Review](https://github.com/Eunhye-yoo/EduPOP)

<p>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&amp;logo=openjdk&amp;logoColor=white" alt="Java" height="24" />
  <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&amp;logo=springboot&amp;logoColor=white" alt="Spring Boot" height="24" />
  <img src="https://img.shields.io/badge/MyBatis-415A77?style=flat-square" alt="MyBatis" height="24" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&amp;logo=mysql&amp;logoColor=white" alt="MySQL" height="24" />
</p>

<p>
  <img src="https://img.shields.io/badge/Thymeleaf-005F0F?style=flat-square&amp;logo=thymeleaf&amp;logoColor=white" alt="Thymeleaf" height="24" />
  <img src="https://img.shields.io/badge/JavaScript-B89B00?style=flat-square&amp;logo=javascript&amp;logoColor=white" alt="JavaScript" height="24" />
  <img src="https://img.shields.io/badge/Chart.js-FF6384?style=flat-square&amp;logo=chartdotjs&amp;logoColor=white" alt="Chart.js" height="24" />
</p>

Implemented class management, instructor and student assignments, and grade analytics using Spring Boot and MyBatis. Reviewed the source to compare where class endpoints enforce academy ownership. [Implementation and review](https://github.com/Eunhye-yoo/EduPOP/blob/main/docs/access-control-review.md)

## Certifications and exams

- Network Administrator Level 2
- Engineer Information Processing — written exam passed
- Linux Master Level 2 — first exam passed
