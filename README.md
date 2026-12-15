# Hi, I'm Nneoma Uwakwe 👋

### Cloud & DevOps Engineer | AWS Certified | Docker, Shell, Python

I build and deploy applications on AWS and automate infrastructure work with shell scripts, Python and containers. The three DevOps projects below were group projects from the HNG DevOps internship, ranging from self-service environments with automatic cleanup to deployments that refuse to ship when the host is unhealthy.

- 🌱 Currently: preparing for the AWS Certified Solutions Architect – Associate exam (planned for 2027)
- 🔭 Working on: personal cloud automation projects and responsive web apps
- 📫 Reach me: [uwakwenneoma@yahoo.com](mailto:uwakwenneoma@yahoo.com) · [LinkedIn](https://www.linkedin.com/in/nneoma-uwakwe)

---

## Certifications 🏅

| Certification | Issuer | Issued | Valid until | Verify |
|---|---|---|---|---|
| AWS Certified Cloud Practitioner | AWS | Feb 2025 | Feb 2028 | [aws.amazon.com/verification](https://aws.amazon.com/verification), validation no. `a9d3604e5518400bb5ed7b40674e1c97` |
| Professional Foundations | ALX Africa | Sep 2024 | – | [Verify certificate](https://intranet.alxswe.com/certificates/82s7B6SpmX) |
<!-- Oracle Cloud Infrastructure 2025 Certified Foundations Associate (Oct 2025 to Oct 2027): add this row back, with a working verification link, once Oracle confirms the badge status. -->

**In progress:** AWS Certified Solutions Architect – Associate (exam planned for 2027)

---

## My Skills 🧠

![AWS](https://img.shields.io/badge/-AWS-232F3E?style=flat-square&logo=amazon-aws&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/-Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![Nginx](https://img.shields.io/badge/-Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![JavaScript](https://img.shields.io/badge/-JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/-React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Node.js](https://img.shields.io/badge/-Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![HTML](https://img.shields.io/badge/-HTML-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/-CSS-1572B6?style=flat-square&logo=css3&logoColor=white)

---

## DevOps Projects ⚙️

*Group projects from the HNG DevOps internship.*

### [DevOps Sandbox Platform](https://github.com/Ada-Mazi/devops-sandbox)
A self-service platform that spins up isolated, temporary Docker environments. Nginx routes traffic to each one, a cleanup daemon destroys them when their time limit expires, a health poller watches them, and a REST API controls it all. Outage simulation lets you break an environment on purpose and watch it recover.
**Built with:** Docker, Nginx, Python (Flask), Bash, Make

### [SwiftDeploy](https://github.com/Ada-Mazi/swiftdeploy)
A declarative CLI that turns one `manifest.yaml` into Nginx and Docker Compose configuration and manages the container lifecycle. Open Policy Agent rules block a deploy when the host is short on disk, CPU or memory, and block a canary promotion when the error rate or P99 latency is too high.
**Built with:** Python, Docker, Nginx, Jinja2, Open Policy Agent (Rego), Prometheus metrics

### [HNG Anomaly Detector](https://github.com/Ada-Mazi/hng-anomaly-detector)
A real-time DDoS and anomaly detection engine that runs beside a Nextcloud server. It compares live request rates in a 60-second sliding window against a 30-minute rolling baseline, flags an IP by z-score or rate multiple, blocks it with iptables, unbans on an escalating schedule, and alerts on Slack. Read the [write-up on dev.to](https://dev.to/nneomau/how-i-built-a-real-time-ddos-detection-engine-from-scratch-beginners-guide-2mde).
**Built with:** Python, Docker Compose, Nginx, iptables

---

## Cloud & Full-Stack Projects on AWS ☁️

### Global Countries Explorer
**Description:**  
A scalable, highly available full-stack web application displaying country information (flags, population, regions) with a **multi-tier AWS architecture**. Optimized for high performance and availability.

**Built with / Technologies:**  
React | Node.js | HTML | CSS | AWS EC2 | AWS S3 | AWS RDS | AWS ALB | CloudWatch

**Gallery:**  
![Screenshot 1](https://imgur.com/BXc1Xln.png)  
![Screenshot 2](https://imgur.com/IUfrEeN.png)  
![Screenshot 3](https://imgur.com/85jGUdi.png)  
![Screenshot 4](https://imgur.com/zpVsGBk.png)  
![Screenshot 5](https://imgur.com/bYPvhN2.png)  
![Screenshot 6](https://imgur.com/oJckOc7.png)  
![Screenshot 7](https://imgur.com/qpuPMyy.png)

---

### SmartSpace Dashboard
**Description:**  
A modern, responsive frontend web app demonstrating **UI/UX design, reusable components, and interactivity**, deployed on AWS for scalability and global access.

**Built with / Technologies:**  
React | HTML | CSS | JavaScript | AWS S3 | AWS CloudFront | AWS Amplify

**Gallery:**  
![Screenshot 1](https://imgur.com/r51waL3.png)  
![Screenshot 2](https://imgur.com/9hGZ47Y.png)  
![Screenshot 3](https://imgur.com/46g4emH.png)  
![Screenshot 4](https://imgur.com/E2OCUO0.png)  
![Screenshot 5](https://imgur.com/9hBe8Qj.png)  
![Screenshot 6](https://imgur.com/JnngWqE.png)  
![Screenshot 7](https://imgur.com/L5yFTXk.png)  
![Screenshot 8](https://imgur.com/MVQvnPg.png)  
![Screenshot 9](https://imgur.com/5XCmMOF.png)

---

### Community Connect Web App
**Description:**  
A responsive web application for local community organizations to manage events, communication, and collaborations. Focused on accessibility, interactivity, and **AWS cloud deployment**.

**Built with / Technologies:**  
React | Node.js | HTML | CSS | AWS S3 | AWS CloudFront | AWS Amplify

*Images can be added when available.*

---

### AWS Cloud Deployment Lab
**Description:**  
A cloud-focused web application demonstrating **AWS deployment best practices**, including secure configuration, frontend-backend connectivity, and performance optimization.

**Built with / Technologies:**  
React | Node.js | HTML | CSS | AWS EC2 | AWS S3 | AWS CloudFront | AWS Amplify

**Gallery:**  
![Screenshot 1](https://imgur.com/ZrFadKH.png)  
![Screenshot 2](https://imgur.com/U5I9enF.png)  
![Screenshot 3](https://imgur.com/ujafaJi.png)  
![Screenshot 4](https://imgur.com/RBQmcbz.png)  
![Screenshot 5](https://imgur.com/HBvT4NK.png)  
![Screenshot 6](https://imgur.com/AdSYKGW.png)  
![Screenshot 7](https://imgur.com/ST32dDk.png)

---

### NextGen Web Platform
**Description:**  
A modern, cloud-hosted web platform showcasing **full-stack development, responsive design, and AWS deployment**. Focuses on scalability, interactive UI, and cloud optimization.

**Built with / Technologies:**  
React | Node.js | HTML | CSS | AWS EC2 | AWS S3 | AWS CloudFront | AWS Amplify

**Gallery:**  
![Screenshot 1](https://imgur.com/aJrVP2V.png)  
![Screenshot 2](https://imgur.com/CqW5HhD.png)  
![Screenshot 3](https://imgur.com/siXtOG1.png)  
![Screenshot 4](https://imgur.com/LXgb8jS.png)  
![Screenshot 5](https://imgur.com/WKMElwX.png)  
![Screenshot 6](https://imgur.com/4EgtlC6.png)  
![Screenshot 7](https://imgur.com/ClfZhHE.png)  
![Screenshot 8](https://imgur.com/Hu53dru.png)

---

---

## Get in Touch 📬

- **Email:** [uwakwenneoma@yahoo.com](mailto:uwakwenneoma@yahoo.com)  
- **LinkedIn:** [Nneoma Uwakwe](https://www.linkedin.com/in/nneoma-uwakwe)
