<div align="center">

<img src="assets/banner.svg" width="100%" alt="homelab" />

**ห้องทดลองเครือข่ายที่บ้าน · ที่ฝึกออกแบบ ติดตั้ง และแก้ปัญหาระบบเครือข่ายของจริง ระหว่างทางสู่การเป็น Network Engineer**

![Status](https://img.shields.io/badge/Status-Planning-FBBF24?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-Networking-6366F1?style=for-the-badge)
![Updated](https://img.shields.io/github/last-commit/gamezaa007/homelab?style=for-the-badge&label=Updated&color=22D3EE)

</div>

<!--
  ✏️ วิธีใช้ repo นี้
  • ทุกส่วนที่เขียนว่า "แผน" คือสิ่งที่ยังไม่ได้ทำ ทำเสร็จแล้วค่อยเปลี่ยนเป็นของจริง
  • เปลี่ยนป้าย Status ด้านบน: Planning → Building → Running  (แก้คำหลัง Status-)
  • ห้าม push รหัสผ่าน, key, IP สาธารณะ หรือข้อมูลลับ (มี .gitignore กันไว้ให้บางส่วนแล้ว)
-->

## 🎯 เป้าหมาย

- เข้าใจเครือข่ายจากการลงมือทำ ไม่ใช่แค่ท่องทฤษฎี
- ฝึกทักษะที่ใช้จริงในงาน Network Administrator / Network Engineer
- เก็บบันทึกทุกขั้นตอน เป็นทั้งคู่มือของตัวเองและ portfolio

## 🗺️ ผังเครือข่าย (แผน)

<!-- ✏️ แก้ผังนี้ให้ตรงกับของจริงเมื่อติดตั้งแล้ว (เขียนแบบ Mermaid: https://mermaid.js.org) -->
```mermaid
flowchart TB
    NET((Internet)) --> ONT[ONT / Modem ของ ISP]
    ONT --> FW[Firewall / Router<br/>pfSense หรือ OPNsense]
    FW --> SW[Managed Switch]
    SW --> V10[VLAN 10 · Management]
    SW --> V20[VLAN 20 · Servers]
    SW --> V30[VLAN 30 · Home / Wi-Fi]
    SW --> V40[VLAN 40 · IoT]
    V20 --> HV[Hypervisor<br/>Proxmox VE]
    HV --> VM1[Linux Server]
    HV --> VM2[DNS / Ad-block]
    HV --> VM3[Monitoring]
```

## 🧰 อุปกรณ์

<!-- ✏️ เพิ่มแถวเมื่อได้อุปกรณ์มา เปลี่ยนสถานะเป็น ✅ ใช้งานอยู่ -->
| อุปกรณ์ | รุ่น / สเปก | หน้าที่ | สถานะ |
|---|---|---|---|
| Router / Firewall | ยังไม่ได้เลือก | กั้นเครือข่าย, จัดการ VLAN, VPN | 📝 แผน |
| Managed Switch | ยังไม่ได้เลือก (ต้องรองรับ VLAN 802.1Q) | แบ่งเครือข่ายเป็นส่วน ๆ | 📝 แผน |
| Server / Mini PC | ยังไม่ได้เลือก | รัน Proxmox และ VM ต่าง ๆ | 📝 แผน |
| Access Point | ยังไม่ได้เลือก | Wi-Fi แยก SSID ตาม VLAN | 📝 แผน |

## 🧩 บริการที่จะติดตั้ง

| บริการ | ใช้ทำอะไร | สิ่งที่ได้เรียนรู้ | สถานะ |
|---|---|---|---|
| pfSense / OPNsense | Firewall + Router | Firewall rule, NAT, DHCP, VLAN | 📝 แผน |
| Proxmox VE | Virtualization | สร้างและจัดการ VM / Container | 📝 แผน |
| Pi-hole / AdGuard Home | DNS + บล็อกโฆษณา | DNS ทำงานอย่างไร | 📝 แผน |
| WireGuard | VPN เข้าบ้านจากข้างนอก | Tunneling, Key-based auth | 📝 แผน |
| Uptime Kuma / Grafana | Monitoring | ติดตามสถานะและกราฟการใช้งาน | 📝 แผน |

## 🌐 แผน IP และ VLAN

ดูรายละเอียดที่ [`docs/network-plan.md`](docs/network-plan.md)

| VLAN | ชื่อ | Subnet (แผน) | ใช้กับ |
|:-:|---|---|---|
| 10 | Management | `10.0.10.0/24` | หน้าจัดการอุปกรณ์เครือข่าย |
| 20 | Servers | `10.0.20.0/24` | Server, VM |
| 30 | Home | `10.0.30.0/24` | คอมพิวเตอร์, มือถือ |
| 40 | IoT | `10.0.40.0/24` | อุปกรณ์อัจฉริยะ (แยกไว้เพื่อความปลอดภัย) |

## ✅ ความคืบหน้า

<!-- ✏️ ทำเสร็จข้อไหน เปลี่ยน [ ] เป็น [x] -->
- [ ] **เฟส 1 · วางแผน**: ออกแบบผังเครือข่าย, IP plan, เลือกอุปกรณ์
- [ ] **เฟส 2 · พื้นฐาน**: ติดตั้ง Firewall และแบ่ง VLAN
- [ ] **เฟส 3 · Server**: ติดตั้ง Proxmox และ Linux VM ตัวแรก
- [ ] **เฟส 4 · บริการ**: DNS, VPN, Monitoring
- [ ] **เฟส 5 · อัตโนมัติ**: backup และตั้งค่าอุปกรณ์ด้วย Ansible

## 📁 โครงสร้าง repo

```
homelab/
├── docs/       เอกสารออกแบบ: ผังเครือข่าย, IP plan
├── configs/    ไฟล์ตั้งค่าอุปกรณ์ (ลบรหัสผ่านออกก่อน push)
└── notes/      บันทึกการเรียนรู้ ปัญหาที่เจอ และวิธีแก้
```

## 📓 บันทึกล่าสุด

<!-- ✏️ เพิ่มลิงก์บันทึกใหม่ไว้บนสุด -->
- [เริ่มต้นโปรเจกต์ homelab](notes/0001-start.md)

---

<div align="center">

ส่วนหนึ่งของเส้นทางสู่ Network Engineer · [**gamezaa007**](https://github.com/gamezaa007)

</div>
