---
sidebar_position: 2
title: Hosted vs Self-Hosted
---

# Hosted vs. Self-Hosted Resgrid

Resgrid runs the **exact same open-source codebase** whether you use our hosted cloud service or run it on your own servers. Choose the option that fits your team's IT capacity and compliance requirements.

## Side-by-Side Comparison

| Capability | Resgrid Hosted (`resgrid.com`) | Self-Hosted (`docs/self-hosted`) |
|---|---|---|
| **Setup time** | Minutes — sign up and start configuring | 1–4 hours (Docker single server or Kubernetes) |
| **Maintenance & upgrades** | Handled automatically by Resgrid | Managed by your IT staff |
| **Push notifications (iOS/Android)** | Included out of the box | Requires your own Firebase/APNs or relay configuration |
| **SMS & Voice alerting** | Ready to provision inside Department Settings | Requires your own Twilio / Vonage / SIP provider accounts |
| **Offline / disconnected field use** | Mobile apps queue actions offline | Supports full offline servers (Windows Laptop or RICK Kit) |
| **Resgrid Omni Apps** | Connect automatically to `resgrid.com` | Supported — users tap **Change Server URL** on sign-in |
| **Optional add-ons** | One-click activation under Subscription & Billing | Feature-flag / self-hosted configuration |
| **Data residency & control** | US and EU regions; optional [Advanced Data Protection](../web-app/data-protection) | 100% inside your own data center or cloud account |

## When to Pick Hosted

Choose **Resgrid Hosted** at [resgrid.com](https://resgrid.com) if:
- You do not have dedicated IT staff to patch servers, databases, SSL certificates, and backups.
- You want reliable iOS/Android push notifications, SMS/text-to-call, email call import, and automatic updates with zero server setup.
- You want to start free (Free Forever plan for up to 10 entities) and scale up as your department grows. A paid plan starts at 10 entities, covers exactly the entities you buy, and unlocks SMS, telephone alerting and the other paid features ([Subscription & Billing](../web-app/subscription-billing)).

## When to Pick Self-Hosted

Choose **Self-Hosted** if:
- Your agency requires on-premises or air-gapped hosting (such as a mobile command trailer or disaster deployment using [Windows Laptop Offline](../self-hosted/laptop) or [RICK](../self-hosted/rick)).
- You have an IT team comfortable running Docker Compose or Kubernetes and managing PostgreSQL/SQL Server, Redis, RabbitMQ, TLS certificates, and backups.

Start here for self-hosting: [Self-Hosted Quick Start](../self-hosted/quick-start).
