# Azure Load Balancer Lab

A hands-on Azure lab that deploys two Linux web servers behind a **Standard Public Load Balancer**. The load balancer receives every incoming HTTP request on one public IP address and distributes the requests across both servers, so the application stays fast, available, and reliable even if one server fails.

---

## What Is a Load Balancer?

A load balancer acts like a traffic police officer for an application. When users send requests, the load balancer decides which backend server should handle each request.

Its main purposes are to:

- **Improve performance** by sharing requests across multiple servers
- **Prevent server overload** by keeping any single server from receiving too much traffic
- **Ensure high availability** so the application keeps running when a server is down
- **Handle failures automatically** by routing traffic only to healthy servers

---

## Lab Architecture

```text
                        Internet
                           |
                  Public IP (Standard)
                  saranya-lb-pip
                           |
                 +---------------------+
                 |  Azure Load Balancer|
                 |     saranya-lb      |
                 |  Rule: TCP 80 -> 80 |
                 |  Probe: TCP 80      |
                 +---------------------+
                    |               |
        +-----------+               +-----------+
        |                                       |
+-----------------+                   +-----------------+
| websservervm-1  |                   | websservervm-2  |
| AlmaLinux 9     |                   | AlmaLinux 9     |
| Apache (httpd)  |                   | Apache (httpd)  |
| 10.0.0.4        |                   | 10.0.0.5        |
+-----------------+                   +-----------------+
        \                                       /
         +-------- saranya-vnet (10.0.0.0/16) --+
                  saranya-subnet / default
```

### Components

| Component | Name | Purpose |
|---|---|---|
| Resource group | `saranya-rg` | Container for all lab resources |
| Virtual network | `saranya-vnet` (10.0.0.0/16) | Private network connecting the VMs and load balancer |
| Subnet | `default` (10.0.0.0/24) | Address range assigned to the web server VMs |
| Virtual machine 1 | `websservervm-1` | Apache web server, serves the first web page |
| Virtual machine 2 | `websservervm-2` | Apache web server, serves the second web page |
| Public IP | `saranya-lb-pip` (Standard, Static) | Single public entry point for users |
| Load balancer | `saranya-lb` (Standard, Public, Regional) | Receives requests and distributes them |
| Backend pool | `saranya-lb-backend-pool` | Group containing both web server VMs |
| Health probe | `saranya-healthrule` (TCP 80) | Checks whether each server is responding |
| Load balancing rule | `saranya-lb-rule` (TCP 80 to 80) | Forwards HTTP traffic to healthy servers |

---

## How It Works

1. A user enters the load balancer's public IP address in a browser.
2. The request reaches the **frontend IP configuration** of the load balancer.
3. The **load balancing rule** matches the request (TCP port 80) and selects a backend server from the pool.
4. The request is forwarded to the chosen VM over the private virtual network.
5. The web server responds, and the response returns to the user through the load balancer.
6. The **health probe** checks each VM every few seconds. If a VM stops responding, the load balancer stops sending traffic to it until it recovers.

---

## Real-Time Working

The lab demonstrates the following behaviour:

- **Traffic distribution:** Refreshing the browser at the load balancer's public IP returns responses from both servers. The first response shows the page from `websservervm-2` (blue background), and the next shows the page from `websservervm-1` (pink background).
- **Single entry point:** Users only need one address. They never need to know the individual server IPs.
- **Failover:** If one VM is stopped, the health probe marks it unhealthy, and all requests are served by the remaining VM without any change on the user side.
- **Private backends:** The web servers are reached only through the load balancer's rule for port 80, while administrators connect over SSH to each VM separately for configuration.

---

## Use Cases

| Scenario | How the load balancer helps |
|---|---|
| **E-commerce website** | Spreads shopping traffic during sales events so no single server becomes slow |
| **Corporate intranet or portal** | Keeps internal applications available if one server is patched or rebooted |
| **Online banking or payment services** | Maintains availability for critical transactions during hardware or software failures |
| **Streaming and media platforms** | Distributes large numbers of simultaneous viewers across many servers |
| **Rolling maintenance and deployments** | Lets engineers update one server at a time with zero downtime for users |
| **Disaster-tolerant design** | Combined with availability zones, keeps the application running if a data center zone fails |

---

## Advantages

- **High availability:** Automatic failover removes single points of failure at the server level.
- **Scalability:** New web servers can be added to the backend pool as traffic grows.
- **Performance:** Work is shared, so response times remain stable under load.
- **Security:** Only the load balancer's public IP is exposed to users; backend servers can be kept on a private network.
- **Simple user experience:** One stable address for the application, regardless of how many servers sit behind it.

## Limitations and Considerations

- Requests are distributed without session awareness by default. Applications that store session data on the local server need session persistence or shared session storage.
- Health probes only check that a port responds. Deeper checks (for example, verifying the database connection) require an HTTP probe on a dedicated health endpoint.
- The Standard SKU load balancer and its static public IP incur charges while running. Delete the lab resources when finished.

---

## Requirements

- An active Azure subscription (free trial or student credits are sufficient for this lab)
- Azure Portal access with permission to create resource groups, networks, VMs, and load balancers
- An SSH client (PowerShell, Terminal, or MobaXterm)
- Basic Linux command-line knowledge

---

## Implementation Steps

### 1. Create the resource group

Azure Portal → **Resource groups** → **+ Create**

- Resource group: `saranya-rg`
- Region: Canada Central (or preferred region)

### 2. Create the virtual network and subnet

Azure Portal → **Virtual networks** → **+ Create**

- Name: `saranya-vnet`
- Address space: `10.0.0.0/16`
- Subnet: `default` (`10.0.0.0/24`)

### 3. Create the web server VMs

Azure Portal → **Virtual machines** → **+ Create**

Create two VMs with the following settings:

| Setting | VM 1 | VM 2 |
|---|---|---|
| Name | `websservervm-1` | `websservervm-2` |
| Resource group | `saranya-rg` | `saranya-rg` |
| Availability zone | Zone 1 | Zone 2 |
| Image | AlmaLinux OS 9 (x64 Gen2) | AlmaLinux OS 9 (x64 Gen2) |
| Size | Standard_D2s_v3 | Standard_D2s_v3 |
| Virtual network | `saranya-vnet` | `saranya-vnet` |
| Inbound ports | HTTP (80), SSH (22) | HTTP (80), SSH (22) |

### 4. Install Apache and deploy a test page on each VM

Connect to each VM over SSH, then run:

```bash
sudo -i
yum install httpd -y
systemctl enable --now httpd
cd /var/www/html
vi index.html
```

Example page for VM 1 (`websservervm-1`):

```html
<!DOCTYPE html>
<html>
<head>
  <title>Azure Web Server 1</title>
  <style>
    body { background-color: pink; color: white; font-family: Arial, sans-serif; text-align: center; margin-top: 10%; }
    h1 { font-size: 48px; }
    h2 { font-size: 28px; }
  </style>
</head>
<body>
  <h1>This webpage is from Saranya</h1>
  <h2>Private IP: 10.0.0.4</h2>
  <h2>Public IP: &lt;VM1 public IP&gt;</h2>
</body>
</html>
```

Use a different background colour and private IP (`10.0.0.5`) on VM 2 so the two servers can be told apart during testing.

### 5. Create the public IP for the load balancer

Azure Portal → **Public IP addresses** → **+ Create**

- Name: `saranya-lb-pip`
- SKU: **Standard**
- Assignment: **Static**

### 6. Create the load balancer

Azure Portal → **Load balancers** → **+ Create**

- Name: `saranya-lb`
- SKU: **Standard**
- Type: **Public**
- Tier: **Regional**
- Frontend IP configuration: `saranya-lb-pip`

### 7. Configure the backend pool

Open `saranya-lb` → **Backend pools** → **+ Add**

- Name: `saranya-lb-backend-pool`
- Virtual network: `saranya-vnet`
- Add `websservervm-1` and `websservervm-2` as IP configurations

### 8. Configure the health probe and load balancing rule

Open `saranya-lb` → **Health probes** → **+ Add**

- Name: `saranya-healthrule`
- Protocol: TCP
- Port: 80

Open `saranya-lb` → **Load balancing rules** → **+ Add**

- Name: `saranya-lb-rule`
- Frontend IP: `saranya-lb-pip`
- Backend pool: `saranya-lb-backend-pool`
- Protocol: TCP
- Port: 80 → Backend port: 80
- Health probe: `saranya-healthrule`

Click **Save**.

---

## Verification

1. Open `saranya-lb` and copy the **Frontend IP address**.
2. Enter the IP in a browser: `http://<load-balancer-public-ip>`
3. Refresh several times. Responses from both web servers should appear.
4. Optional failover test: stop `websservervm-1` from the portal. Refresh the browser. All responses should now come from `websservervm-2`. Start the VM again to restore both servers.

---

## Cleanup

To avoid ongoing charges, delete the resource group after the lab:

```bash
az group delete --name saranya-rg --yes --no-wait
```

Or delete `saranya-rg` from the Azure Portal.

---

## Author

**Saranya T**
Computer Science Engineering graduate
Focus: Linux System Administration and Azure Cloud Infrastructure

GitHub: [github.com/saranya149](https://github.com/saranya149)
