📅 Day 1: Load Balancing
🔹 Concept

When your system grows, a single server can’t handle all traffic. A load balancer distributes incoming requests across multiple servers so no single machine is overwhelmed.

<img width="1045" height="592" alt="image" src="https://github.com/user-attachments/assets/5643f565-2fe1-4c75-8973-65bddaef7073" />


Types of Load Balancing:

Round Robin – Each request goes to the next server in order.

Least Connections – Send traffic to the server with the fewest active connections.

IP Hashing – Same client IP always goes to the same server (useful for session consistency).

Random / Weighted – Distribute based on random or server weight (capacity).

🔹 Example in Real Life

Food delivery app (like Pathao Food / UberEats)
When thousands of users order at the same time, a load balancer ensures requests are distributed evenly across backend servers so one server doesn’t crash.

Netflix – Uses load balancers to route streaming requests across many servers worldwide.

🔹 Small Code Example (C# – Round Robin)

<img width="762" height="673" alt="image" src="https://github.com/user-attachments/assets/fb9af3ea-a2f3-4deb-a00e-c9a5a3e4499f" />

Output:

Request 0 → Server1
Request 1 → Server2
Request 2 → Server3
Request 3 → Server1

🔹 Real Use Case Implementation

In production, you don’t write your own load balancer. You use:

NGINX / HAProxy (software load balancers)

AWS Elastic Load Balancer (ELB)

Cloudflare / F5 for global traffic

For example, if you deploy your ASP.NET Core APIs on 3 EC2 instances in AWS, you can use AWS ELB to automatically route requests between them.

✅ Takeaway for today:
Load Balancing ensures scalability, reliability, and high availability in distributed systems.
