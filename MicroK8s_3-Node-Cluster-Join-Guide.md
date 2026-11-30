# วิธีสร้าง MicroK8s Cluster แบบ 3 Nodes ทีละขั้นตอน

คู่มือนี้กำหนดให้ทั้ง 3 เครื่องเป็น **Control Plane + Worker** เพื่อให้ได้ MicroK8s แบบ High Availability หรือ HA โดยอัตโนมัติ เหมาะกับ IP ที่อยู่ใน subnet เดียวกันดังนี้

| Node | Hostname | IP address | หน้าที่ |
|---|---|---:|---|
| Node 1 | `microk8s-node1` | `192.168.99.27` | Control Plane + Worker และใช้เริ่มต้น Cluster |
| Node 2 | `microk8s-node2` | `192.168.99.28` | Control Plane + Worker |
| Node 3 | `microk8s-node3` | `192.168.99.29` | Control Plane + Worker |

MicroK8s เปิดใช้ HA โดยอัตโนมัติเมื่อ Cluster มี 3 nodes ขึ้นไป โดย datastore จะถูก replicate ระหว่าง nodes และรองรับการเสียหายพร้อมกันได้หนึ่ง node

> **สมมติฐาน:** ใช้ Ubuntu Server, ทั้งสามเครื่องอยู่ใน VLAN/Subnet เดียวกัน และยังไม่มี workload สำคัญอยู่บน MicroK8s เดิม

---

## ภาพรวมขั้นตอน

```mermaid
flowchart LR
    N1["Node 1<br/>192.168.99.27<br/>Initial Control Plane"]
    N2["Node 2<br/>192.168.99.28<br/>Control Plane + Worker"]
    N3["Node 3<br/>192.168.99.29<br/>Control Plane + Worker"]

    N1 -->|"microk8s add-node<br/>microk8s join"| N2
    N1 -->|"microk8s add-node<br/>microk8s join"| N3

    N1 <-->|"dqlite / Cluster Network"| N2
    N2 <-->|"dqlite / Cluster Network"| N3
    N3 <-->|"dqlite / Cluster Network"| N1
```

---

# ขั้นตอนที่ 1: ตรวจสอบระบบทั้งสามเครื่อง

ทำขั้นตอนนี้บน **ทั้ง 3 nodes**

## 1.1 ตรวจสอบ IP address

### Node 1

```bash
ip -br address
ip route
```

ต้องพบ IP:

```text
192.168.99.27
```

### Node 2

```bash
ip -br address
ip route
```

ต้องพบ IP:

```text
192.168.99.28
```

### Node 3

```bash
ip -br address
ip route
```

ต้องพบ IP:

```text
192.168.99.29
```

แนะนำให้ IP ทั้งสามเครื่องเป็น **Static IP** หรือ DHCP Reservation เพราะการเปลี่ยน IP หลัง join cluster อาจทำให้ certificate, dqlite และการสื่อสารระหว่าง nodes มีปัญหา

## 1.2 ตั้งค่า hostname

### Node 1: `192.168.99.27`

```bash
sudo hostnamectl set-hostname microk8s-node1
```

### Node 2: `192.168.99.28`

```bash
sudo hostnamectl set-hostname microk8s-node2
```

### Node 3: `192.168.99.29`

```bash
sudo hostnamectl set-hostname microk8s-node3
```

ตรวจสอบ:

```bash
hostnamectl
hostname
```

> Hostname ของแต่ละ node ต้องไม่ซ้ำกัน เพราะ Kubernetes ใช้ hostname เป็นชื่อ Node Object

## 1.3 เพิ่มข้อมูลลง `/etc/hosts`

ทำบน **ทั้ง 3 nodes**

```bash
sudo nano /etc/hosts
```

เพิ่ม:

```text
192.168.99.27 microk8s-node1
192.168.99.28 microk8s-node2
192.168.99.29 microk8s-node3
```

หรือใช้คำสั่ง:

```bash
cat <<'HOSTS' | sudo tee -a /etc/hosts
192.168.99.27 microk8s-node1
192.168.99.28 microk8s-node2
192.168.99.29 microk8s-node3
HOSTS
```

ตรวจสอบ:

```bash
getent hosts microk8s-node1
getent hosts microk8s-node2
getent hosts microk8s-node3
```

ทดสอบการเชื่อมต่อ:

```bash
ping -c 3 192.168.99.27
ping -c 3 192.168.99.28
ping -c 3 192.168.99.29
```

## 1.4 ตรวจสอบเวลา

เวลาในแต่ละ node ต้องตรงกัน เพราะ certificate และการสื่อสารระหว่าง nodes อาศัยเวลาของระบบ Canonical ระบุว่าแต่ละ instance ควรอัปเดตเวลาจาก NTP เพื่อให้ inter-node communication ทำงานถูกต้อง

ทำบนทั้งสามเครื่อง:

```bash
timedatectl
sudo timedatectl set-ntp true
```

ติดตั้ง `chrony` หากต้องการใช้ NTP service โดยตรง:

```bash
sudo apt update
sudo apt install -y chrony
sudo systemctl enable --now chrony
```

ตรวจสอบ:

```bash
chronyc tracking
chronyc sources -v
timedatectl status
```

ค่าที่ต้องการ:

```text
System clock synchronized: yes
NTP service: active
```

---

# ขั้นตอนที่ 2: เตรียม Firewall

MicroK8s ใช้พอร์ตสำคัญ เช่น:

- TCP `16443`: Kubernetes API Server
- TCP `10250`: kubelet
- TCP `25000`: MicroK8s cluster-agent สำหรับ join cluster
- TCP `19001`: dqlite datastore
- UDP `4789`: Calico VXLAN network

## ทางเลือก A: ทดสอบโดยปิด UFW ชั่วคราว

ถ้าเป็นระบบ Lab:

```bash
sudo ufw status
sudo ufw disable
```

ใช้เพื่อทดสอบเท่านั้น ไม่แนะนำสำหรับ Production

## ทางเลือก B: เปิดเฉพาะจากวง Cluster

ทำบน **ทั้ง 3 nodes**

```bash
sudo ufw allow from 192.168.99.0/24 to any port 16443 proto tcp
sudo ufw allow from 192.168.99.0/24 to any port 10250 proto tcp
sudo ufw allow from 192.168.99.0/24 to any port 25000 proto tcp
sudo ufw allow from 192.168.99.0/24 to any port 19001 proto tcp
sudo ufw allow from 192.168.99.0/24 to any port 4789 proto udp
```

หากจะ expose service ด้วย NodePort ให้เปิดช่วง:

```bash
sudo ufw allow from 192.168.99.0/24 to any port 30000:32767 proto tcp
sudo ufw allow from 192.168.99.0/24 to any port 30000:32767 proto udp
```

เปิด UFW:

```bash
sudo ufw enable
sudo ufw status numbered
```

> ไม่ควรเปิดพอร์ต `16443`, `19001` และ `25000` ให้กับอินเทอร์เน็ตโดยตรง ให้จำกัดเฉพาะ subnet ที่เชื่อถือได้

---

# ขั้นตอนที่ 3: ติดตั้ง MicroK8s

ทำบน **ทั้ง 3 nodes**

## 3.1 อัปเดตระบบ

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y snapd
sudo systemctl enable --now snapd.socket
```

## 3.2 ติดตั้ง MicroK8s เวอร์ชันเดียวกัน

ควร pin Kubernetes version channel ให้เหมือนกันทุกเครื่อง เช่น สมมติเลือกเวอร์ชัน `1.34`:

```bash
sudo snap install microk8s --classic --channel=1.34/stable
```

> หากองค์กรกำหนดเวอร์ชันอื่น ให้เปลี่ยน `1.34/stable` เป็น channel ที่ต้องการ แต่ทั้งสามเครื่องต้องใช้ channel เดียวกัน

หากติดตั้งอยู่แล้ว ตรวจสอบเวอร์ชัน:

```bash
sudo snap list microk8s
sudo microk8s version
```

ทั้งสามเครื่องต้องได้ version เดียวกัน

## 3.3 เพิ่มผู้ใช้เข้า group `microk8s`

```bash
sudo usermod -aG microk8s "$USER"
sudo mkdir -p "$HOME/.kube"
sudo chown -R "$USER":"$USER" "$HOME/.kube"
newgrp microk8s
```

หรือ logout แล้ว login ใหม่หนึ่งครั้ง

ตรวจสอบ:

```bash
id
```

ต้องพบ group `microk8s`

## 3.4 รอให้ MicroK8s พร้อมใช้งาน

```bash
microk8s status --wait-ready
microk8s kubectl get nodes -o wide
```

ก่อน join แต่ละเครื่องจะเห็นตัวเองเป็น single-node cluster ของตนเอง

---

# ขั้นตอนที่ 4: ตรวจสอบ Network ก่อน Join

## 4.1 ทดสอบจาก Node 2 ไป Node 1

บน `192.168.99.28`:

```bash
ping -c 3 192.168.99.27
nc -zv 192.168.99.27 25000
```

## 4.2 ทดสอบจาก Node 3 ไป Node 1

บน `192.168.99.29`:

```bash
ping -c 3 192.168.99.27
nc -zv 192.168.99.27 25000
```

หากไม่มี `nc`:

```bash
sudo apt install -y netcat-openbsd
```

พอร์ต `25000` ต้องเชื่อมต่อได้ เพราะเป็น cluster-agent ที่ใช้ token สำหรับอนุญาตการ join

---

# ขั้นตอนที่ 5: เตรียม Node 1 เป็น Initial Cluster Node

ทำบน **Node 1: `192.168.99.27`**

```bash
microk8s status --wait-ready
microk8s kubectl get nodes -o wide
hostname
hostname -I
ip route get 192.168.99.28
ip route get 192.168.99.29
```

ผลที่ต้องการคือ traffic ไป Node 2 และ Node 3 ออกจาก interface ที่มี IP `192.168.99.27`

---

# ขั้นตอนที่ 6: Join Node 2 เข้าสู่ Cluster

## 6.1 สร้าง Join Token บน Node 1

บน `192.168.99.27`:

```bash
microk8s add-node
```

คำสั่งจะสร้าง join command ลักษณะนี้:

```text
From the node you wish to join to this cluster, run the following:

microk8s join 192.168.99.27:25000/xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx/yyyyyyyyyyyy
```

> Token ด้านบนเป็นเพียงตัวอย่าง ต้องใช้ Token จริงที่ Node 1 สร้างให้ ห้ามคัดลอก `xxxxxxxx` ไปใช้งาน

## 6.2 รัน Join Command บน Node 2

บน **Node 2: `192.168.99.28`** นำคำสั่งที่ได้จาก Node 1 มารัน:

```bash
microk8s join 192.168.99.27:25000/<TOKEN>/<CLUSTER-CERT>
```

ตัวอย่างรูปแบบ:

```bash
microk8s join 192.168.99.27:25000/aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/bbbbbbbbbbbb
```

**ไม่ต้องใส่ `--worker`** เพราะเราต้องการให้ Node 2 เป็น control-plane node เพื่อสร้าง HA Cluster

รอจนคำสั่งเสร็จ จากนั้นตรวจสอบ:

```bash
microk8s status --wait-ready
```

## 6.3 ตรวจสอบจาก Node 1

```bash
microk8s kubectl get nodes -o wide
```

ควรเห็น:

```text
NAME              STATUS   ROLES    INTERNAL-IP
microk8s-node1    Ready    <none>   192.168.99.27
microk8s-node2    Ready    <none>   192.168.99.28
```

> การแสดง `ROLES` เป็น `<none>` ไม่ได้หมายความว่า join ผิด ให้ตรวจสอบ HA และ datastore เพิ่มเติมหลังครบสาม nodes

---

# ขั้นตอนที่ 7: Join Node 3 เข้าสู่ Cluster

ควรสร้าง token ใหม่สำหรับ Node 3 เพื่อให้แยกการใช้งานและลดความเสี่ยงจาก token เดิม

## 7.1 สร้าง Token ใหม่บน Node 1

```bash
microk8s add-node
```

จะได้คำสั่งใหม่:

```bash
microk8s join 192.168.99.27:25000/<NEW-TOKEN>/<CLUSTER-CERT>
```

## 7.2 รันบน Node 3

บน **Node 3: `192.168.99.29`**

```bash
microk8s join 192.168.99.27:25000/<NEW-TOKEN>/<CLUSTER-CERT>
microk8s status --wait-ready
```

ไม่ต้องใส่ `--worker`

## 7.3 ตรวจสอบจาก Node 1

```bash
microk8s kubectl get nodes -o wide
```

ผลลัพธ์ควรมีครบสามเครื่อง:

```text
NAME              STATUS   ROLES    AGE   VERSION   INTERNAL-IP
microk8s-node1    Ready    <none>   ...   ...       192.168.99.27
microk8s-node2    Ready    <none>   ...   ...       192.168.99.28
microk8s-node3    Ready    <none>   ...   ...       192.168.99.29
```

---

# ขั้นตอนที่ 8: ตรวจสอบว่า HA ทำงาน

บน Node ใดก็ได้:

```bash
microk8s status
```

ควรพบข้อความคล้าย:

```text
microk8s is running
high-availability: yes
datastore master nodes:
192.168.99.27:19001
192.168.99.28:19001
192.168.99.29:19001
```

ตรวจสอบระบบ Kubernetes:

```bash
microk8s kubectl get nodes -o wide
microk8s kubectl get pods -A -o wide
microk8s kubectl get endpoints -A
```

ทุก node ต้องเป็น `Ready`:

```bash
microk8s kubectl wait \
  --for=condition=Ready \
  node/microk8s-node1 \
  node/microk8s-node2 \
  node/microk8s-node3 \
  --timeout=300s
```

---

# ขั้นตอนที่ 9: เปิด Add-ons ที่จำเป็น

ให้เปิด add-on จาก **Node 1 เพียงเครื่องเดียว** เพราะการตั้งค่าจะกระจายระดับ Cluster

## 9.1 เปิด DNS

```bash
microk8s enable dns
microk8s kubectl get pods -n kube-system -o wide
```

## 9.2 เปิด Metrics Server

```bash
microk8s enable metrics-server
```

รอประมาณ 1–3 นาที แล้วตรวจสอบ:

```bash
microk8s kubectl top nodes
microk8s kubectl top pods -A
```

## 9.3 เปิด RBAC

```bash
microk8s enable rbac
```

## 9.4 Storage ต้องพิจารณาเป็นพิเศษ

สำหรับ Lab สามารถใช้:

```bash
microk8s enable hostpath-storage
```

แต่ `hostpath-storage` เก็บข้อมูลบน local disk ของ node ที่ Pod ทำงานอยู่ ไม่ใช่ replicated storage ระหว่าง nodes

สำหรับ Production ควรพิจารณา:

- Rook-Ceph
- Longhorn
- NFS CSI
- External Ceph
- Storage ของระบบ Virtualization หรือ SAN

---

# ขั้นตอนที่ 10: ทดสอบ Deploy Application

สร้าง Deployment จำนวน 3 replicas:

```bash
microk8s kubectl create deployment nginx \
  --image=nginx:stable \
  --replicas=3
```

รอให้พร้อม:

```bash
microk8s kubectl rollout status deployment/nginx --timeout=300s
microk8s kubectl get pods -o wide
```

สร้าง NodePort Service:

```bash
microk8s kubectl expose deployment nginx \
  --type=NodePort \
  --port=80
```

ดูพอร์ต:

```bash
microk8s kubectl get service nginx
```

ตัวอย่าง:

```text
NAME    TYPE       CLUSTER-IP       EXTERNAL-IP   PORT(S)
nginx   NodePort   10.152.183.100   <none>        80:31234/TCP
```

ทดสอบจากเครื่องในเครือข่าย:

```bash
curl http://192.168.99.27:31234
curl http://192.168.99.28:31234
curl http://192.168.99.29:31234
```

เปลี่ยน `31234` ให้ตรงกับ NodePort ที่ระบบสร้างจริง

---

# ขั้นตอนที่ 11: ทดสอบ HA แบบปลอดภัย

ก่อนทดสอบ ต้องยืนยันว่า:

```bash
microk8s status
```

แสดง:

```text
high-availability: yes
```

จากนั้นหยุด MicroK8s บน Node 3:

```bash
microk8s stop
```

บน Node 1 ตรวจสอบ:

```bash
microk8s kubectl get nodes
microk8s kubectl get pods -A -o wide
```

Node 3 จะเปลี่ยนเป็น `NotReady` หลังผ่านไประยะหนึ่ง แต่ Cluster API และ workload บน Node 1/2 ควรยังทำงาน

เปิด Node 3 กลับคืน:

```bash
microk8s start
microk8s status --wait-ready
```

ตรวจสอบ:

```bash
microk8s kubectl get nodes -o wide
```

> Cluster แบบ 3 control-plane nodes รองรับการเสียหนึ่ง node อย่าหยุดพร้อมกันสอง nodes เพราะ dqlite จะเสีย quorum

---

# คำสั่งตรวจสอบที่ใช้งานบ่อย

## ตรวจสอบ Cluster

```bash
microk8s status
microk8s kubectl cluster-info
microk8s kubectl get nodes -o wide
microk8s kubectl get pods -A -o wide
```

## ตรวจสอบ service ของ MicroK8s

```bash
sudo snap services microk8s
systemctl list-units 'snap.microk8s*'
```

## ตรวจสอบพอร์ต

```bash
sudo ss -lntup | grep -E '16443|10250|19001|25000|4789'
```

## เก็บข้อมูลวิเคราะห์ปัญหา

```bash
sudo microk8s inspect
```

## ตรวจสอบ log

```bash
sudo journalctl -u snap.microk8s.daemon-kubelite -n 200 --no-pager
sudo journalctl -u snap.microk8s.daemon-cluster-agent -n 200 --no-pager
sudo journalctl -u snap.microk8s.daemon-k8s-dqlite -n 200 --no-pager
```

---

# การแก้ปัญหาที่พบบ่อย

## 1. Join แล้วขึ้น Connection refused

ตรวจสอบบน Node 1:

```bash
microk8s status --wait-ready
sudo ss -lntp | grep 25000
sudo ufw status numbered
```

ตรวจสอบจาก Node 2 หรือ Node 3:

```bash
nc -zv 192.168.99.27 25000
```

สาเหตุหลัก:

- UFW หรือ Firewall ปิดพอร์ต TCP `25000`
- MicroK8s บน Node 1 ยังไม่พร้อม
- Routing ผิด interface
- ใช้ IP ที่เป็น NAT, VPN หรือ Docker bridge แทน LAN IP

## 2. Token หมดอายุหรือใช้ไม่ได้

กลับไปสร้าง token ใหม่บน Node 1:

```bash
microk8s add-node
```

ตัวอย่างสร้าง token ที่หมดอายุใน 10 นาที:

```bash
microk8s add-node --token-ttl 600
```

## 3. Node เคยอยู่ Cluster อื่นมาก่อน

หาก node นั้นไม่มีข้อมูลสำคัญและต้องการล้าง MicroK8s เดิม:

```bash
microk8s leave
microk8s reset
microk8s status --wait-ready
```

จากนั้นสร้าง token ใหม่และ join อีกครั้ง

> `microk8s reset` ล้าง workload และการตั้งค่าของ MicroK8s บนเครื่องนั้น ห้ามใช้กับ node ที่มีข้อมูลสำคัญโดยไม่สำรองข้อมูล

## 4. Node เป็น `NotReady`

```bash
microk8s kubectl describe node microk8s-node2
microk8s kubectl get pods -A -o wide
sudo journalctl -u snap.microk8s.daemon-kubelite -n 200 --no-pager
microk8s kubectl get pods -n kube-system -o wide
sudo ss -lunp | grep 4789
```

หาก UFW เปิดอยู่ ตรวจสอบว่า UDP `4789` เชื่อมถึงกันได้ระหว่างทั้งสาม nodes

## 5. Cluster ไม่แสดง `high-availability: yes`

```bash
microk8s status
microk8s kubectl get nodes -o wide
sudo ss -lntp | grep 19001
nc -zv 192.168.99.27 19001
nc -zv 192.168.99.28 19001
nc -zv 192.168.99.29 19001
```

ต้องมีครบอย่างน้อย 3 control-plane nodes และ TCP `19001` ต้องสื่อสารถึงกันได้

---

# วิธีนำ Node ออกจาก Cluster

สมมติต้องการนำ Node 3 ออก

## 1. รันบน Node 3

```bash
microk8s leave
```

## 2. รันบน Node 1

```bash
microk8s kubectl get nodes
microk8s remove-node microk8s-node3
```

หาก Node 3 เสียและไม่สามารถรัน `leave` ได้:

```bash
microk8s remove-node microk8s-node3 --force
```

ตรวจสอบ:

```bash
microk8s kubectl get nodes
microk8s status
```

> หลังนำออกจะเหลือเพียงสอง nodes ซึ่งไม่ใช่ขนาดที่เหมาะสมสำหรับ quorum-based HA ควรเพิ่ม node ใหม่กลับมาให้ครบสามโดยเร็ว

---

# Checklist หลังติดตั้ง

- [ ] IP ทั้งสามเครื่องเป็น Static IP
- [ ] Hostname ไม่ซ้ำกัน
- [ ] `/etc/hosts` มีข้อมูลครบ
- [ ] เวลาของทั้งสามเครื่องตรงกัน
- [ ] MicroK8s ทั้งสามเครื่องใช้เวอร์ชันเดียวกัน
- [ ] TCP `25000`, `16443`, `10250`, `19001` เชื่อมถึงกัน
- [ ] UDP `4789` เชื่อมถึงกัน
- [ ] Node 2 และ Node 3 join โดยไม่ใส่ `--worker`
- [ ] `microk8s kubectl get nodes` แสดงครบสาม nodes และเป็น `Ready`
- [ ] `microk8s status` แสดง `high-availability: yes`
- [ ] DNS Pod เป็น `Running`
- [ ] ทดสอบ Deployment และ Service สำเร็จ
- [ ] ยังไม่ใช้ `hostpath-storage` กับข้อมูลสำคัญโดยไม่มี backup
- [ ] ไม่เปิด Cluster API หรือ dqlite ให้กับอินเทอร์เน็ตโดยตรง

---

# ลำดับคำสั่งแบบย่อ

```bash
# ทำบนทั้ง 3 nodes
sudo snap install microk8s --classic --channel=1.34/stable
sudo usermod -aG microk8s "$USER"
sudo mkdir -p "$HOME/.kube"
sudo chown -R "$USER":"$USER" "$HOME/.kube"
newgrp microk8s
microk8s status --wait-ready
```

```bash
# Node 1: 192.168.99.27
microk8s add-node
```

```bash
# Node 2: 192.168.99.28
microk8s join 192.168.99.27:25000/<TOKEN-1>/<CLUSTER-CERT>
```

```bash
# Node 1: สร้าง token ใหม่
microk8s add-node
```

```bash
# Node 3: 192.168.99.29
microk8s join 192.168.99.27:25000/<TOKEN-2>/<CLUSTER-CERT>
```

```bash
# ตรวจสอบจาก Node 1
microk8s kubectl get nodes -o wide
microk8s status
microk8s enable dns metrics-server rbac
```

---

# เอกสารอ้างอิง

- [Create a MicroK8s cluster](https://canonical.com/microk8s/docs/clustering)
- [MicroK8s command reference](https://canonical.com/microk8s/docs/command-reference)
- [MicroK8s services and ports](https://canonical.com/microk8s/docs/services-and-ports)
