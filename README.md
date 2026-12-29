# AWS Global Infrastructure: Visual Learning Notes

By **Harshitha B**, final-year B.E. Electronics and Communication Engineering
student at Meenakshi College of Engineering, India, with interests in VLSI,
embedded systems and information technology.

This repository contains my 13-page visual guide to the AWS Global
Infrastructure: Regions, Availability Zones, Edge Locations, Local Zones and
Wavelength Zones, with a comparison table, production use cases, 15 interview
questions with answers, and a revision checklist.

## What I learned

- AWS has 40 launched Geographic Regions and 127 Availability Zones,
  as of December 2026.
- A Region is a geographic area containing multiple Availability Zones.
- An Availability Zone is one or more discrete data centers with redundant
  power, networking and connectivity, designed as an independent failure domain.
- Edge Locations are CloudFront Points of Presence that cache content close
  to users for low latency.
- Local Zones place AWS services closer to metropolitan users, and Wavelength
  Zones embed AWS compute inside telecommunications 5G networks.

## Key concepts

| Layer | Remember |
| --- | --- |
| Region | Where workloads live |
| Availability Zone | How they survive failure |
| Edge Location | How content gets close to users |
| Local / Wavelength Zone | How compute gets closer to users |

## How to choose a Region

1. Latency: pick a Region close to most users.
2. Compliance: follow data-residency laws and company policy.
3. Service availability: check that the services you need are offered there.
4. Cost: compare pricing, including data transfer, between Regions.

My example: for my first EC2 practice I used Asia Pacific (Mumbai),
ap-south-1, launched harshitha_linux on Amazon Linux 2023 with a t3.micro
instance, and terminated it after practice to avoid unnecessary charges.

## Key learnings

- One Region has multiple Availability Zones for high availability.
- Deploy across at least two Availability Zones to survive a failure.
- Edge Locations bring content closer to users for low latency.
- Multi-AZ is for high availability; multi-Region is for disaster recovery
  and global users.

## Interview questions

1. **What is an AWS Region?** A geographic area with multiple Availability Zones.
2. **What is an Availability Zone?** One or more discrete data centers with
   redundant power and networking.
3. **What is an Edge Location?** A CloudFront Point of Presence that caches
   content near users.
4. **How do you choose a Region?** Latency, compliance, service availability
   and cost.
5. **What is ap-south-1?** The Asia Pacific (Mumbai) Region code.

The complete guide contains 15 interview questions with answers.

## Full guide

The complete 13-page illustrated PDF guide is included in this repository:
`Harshitha-B-AWS-Global-Infrastructure-Guide.pdf`

## Acknowledgement

I sincerely thank Ulhas Narwade (Cloud Messenger) for his guidance and
encouragement, and Amazon Web Services (AWS) for a platform where students
can practise genuine cloud skills.

## Connect with me

- LinkedIn: https://www.linkedin.com/in/harshitha-seervi9
- GitHub: https://github.com/harshithaseervi05-a11y

---

*Part of my cloud learning journey as a final-year Electronics and
Communication Engineering student interested in VLSI, embedded systems and
information technology.*

Source: AWS Global Infrastructure,
https://aws.amazon.com/about-aws/global-infrastructure/
(counts checked December 2026).
