# Private Flask App on Custom VPC + Regional External HTTP(S) Load Balancer + Custom Domain (GoDaddy + Cloud DNS)

## Repository Structure

- [`app/app.py`](app/app.py) — Python Flask application serving `/` and `/health` on port `8080`
- [`app/requirements.txt`](app/requirements.txt) — Python dependencies (`flask`, `gunicorn`)
- [`scripts/startup.sh`](scripts/startup.sh) — VM bootstrap script configuring the virtual environment, Gunicorn, and `systemd` service

---

## Pre-requisites

- A Google Cloud project with billing enabled
- Basic familiarity with the GCP Console (**UI only**; CLI optional for verification)
- A GoDaddy domain (`sufi-devops.xyz`)
- Consistent region selection across all resources (`us-central1`)

---

## Step 1 — Create the VPC and Subnets

1. **Create Custom VPC:**
   - Go to **VPC network → VPC networks → Create VPC network**
   - **Name:** `prod-vpc`
   - **Subnet creation mode:** Custom
   - Add subnets in `us-central1`:
     - `subnet-public` — IP range: `10.10.10.0/24`
     - `subnet-app` — IP range: `10.10.20.0/24`
   - Click **Create**.

2. **Create Proxy-Only Subnet** *(required for Regional External HTTP(S) Load Balancer)*:
   - Go to **VPC networks → prod-vpc → Subnetworks → Create subnetwork**
   - **Name:** `subnet-proxy-only`
   - **Region:** `us-central1`
   - **IP range:** `10.10.30.0/24`
   - **Purpose:** Regional Managed Proxy (proxy-only)
   - Click **Create**.

---

## Step 2 — Cloud Router and Cloud NAT

Configure outbound internet access so private VMs (with no external IPs) can download `apt` and `pip` packages:

1. Go to **Network services → Cloud NAT → Create NAT gateway**
   - **Name:** `nat-us-central1`
   - **Region:** `us-central1`
   - **Network:** `prod-vpc`
   - **Cloud Router:** Create new → `router-us-central1`
   - **NAT IP addresses:** Auto-allocate
   - **Subnetworks:** Select `subnet-app`
   - Click **Create**.

---

## Step 3 — Create Firewall Rules for Health Checks and Data Plane

Create two ingress rules allowing traffic on TCP `8080`:

1. **Allow Google Health-Check Ranges:**
   - Go to **VPC network → Firewall -> Create firewall rule**
   - **Name:** `allow-health-checks-8080`
   - **Direction:** Ingress
   - **Targets:** All instances in the network
   - **Source IPv4 ranges:** `35.191.0.0/16`, `130.211.0.0/22`
   - **Protocols/ports:** `TCP:8080`
   - Click **Create**.

2. **Allow Load Balancer Data-Plane Traffic:**
   - Go to **VPC network → Firewall -> Create firewall rule**
   - **Name:** `allow-proxy-only-8080`
   - **Direction:** Ingress
   - **Targets:** All instances in the network
   - **Source IPv4 ranges:** `10.10.30.0/24` *(proxy-only subnet CIDR)*
   - **Protocols/ports:** `TCP:8080`
   - Click **Create**.

---

## Step 4 — Create the Instance Template

1. Go to **Compute Engine → Instance templates → Create instance template**
   - **Name:** `tmpl-flask-app`
   - **Machine type:** `e2-micro` or `e2-small`
   - **Boot disk:** Debian/Ubuntu LTS
   - **Networking:**
     - **Network:** `prod-vpc`
     - **Subnet:** `subnet-app`
     - **External IP:** None *(keep instances private)*
   - **Firewall:** Leave unchecked *(handled by Step 3 rules)*
   - **Automation → Startup script:** Paste the contents of [`scripts/startup.sh`](scripts/startup.sh)
   - Click **Create**.

---

## Step 5 — Create the Managed Instance Group (MIG)

1. Go to **Compute Engine → Instance groups → Create instance group**
   - **Name:** `mig-flask-app`
   - **Location:** Single zone (`us-central1-a`)
   - **Instance template:** `tmpl-flask-app`
   - **Autoscaling:** Min `2`, Max `4`
   - Click **Create**.

---

## Step 6 — Create the Regional External HTTP(S) Load Balancer

1. **Initialize Load Balancer:**
   - Go to **Network services → Load balancing → Create load balancer**
   - Choose **Application Load Balancer** → **From Internet to my VMs or serverless services**
   - **Load balancer scope:** Regional (`us-central1`)
2. **Frontend Configuration:**
   - **Protocol:** HTTP | **Port:** `80`
   - **IP address:** Reserve static External IPv4
   - **VPC network:** `prod-vpc`
3. **Backend Configuration:**
   - **Backend type:** Instance group (`mig-flask-app`)
   - **Port:** `8080`
   - **Health check:** Create new → HTTP on port `8080`, Request path `/health`
4. **Routing & Proxy Subnet:**
   - Use the default URL map pointing to the backend above and verify `subnet-proxy-only` is attached.
5. **Review & Create:**
   - Provision the load balancer and confirm `http://External IPv4/` returns `Hello from Flask on GCP (private subnet)!`.

---

## Step 7 — Domain Setup (GoDaddy + Cloud DNS)

1. **Create a Cloud DNS Public Zone:**
   - Go to **Network services → Cloud DNS → Create zone**
   - **Zone type:** Public
   - **Zone name:** `sufi-devops-zone` 
   - **DNS name:** `sufi-devops.xyz.`   ## Your domain name
   - Click **Create** and copy the 4 assigned nameservers (`ns-cloud-a1.googledomains.com` through `ns-cloud-a4.googledomains.com`).

2. **Add Apex `A` Record in Cloud DNS:**
   - Click **Add standard**
   - **Record type:** `A`
   - **DNS name:** *(leave blank for apex)*
   - **TTL:** `300`
   - **IPv4 address:** `External IPv4`
   - Click **Save**.

3. **Delegate Domain Nameservers in GoDaddy:**
   - Open your domain's **DNS → Nameservers** settings in GoDaddy.
   - Select **I'll use my own nameservers**, paste the 4 Google Cloud nameservers *(without trailing dots)*, and save.

---

## Step 8 — Validate

**By Load Balancer IP:**
```bash
curl -i http://External IPv4/
curl -i http://External IPv4/health
curl -i http://sufi-devops.xyz/
curl -i http://sufi-devops.xyz/health
