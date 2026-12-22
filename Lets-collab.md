# SSH Lab: ต่อเข้าเซิร์ฟเวอร์เดียวกันจากหลายอุปกรณ์

งานกลุ่ม [ Let's Collab ] · ให้สมาชิกทุกคน ssh เข้ามาที่เครื่องเดียวกันพร้อมกัน แล้วตรวจด้วยคำสั่ง `who`

**เซิร์ฟเวอร์:** Ubuntu 22.04 LTS บน WSL2 (Windows 11) · `192.168.21.106:2222` · Wi-Fi วงเดียวกัน · WSL โหมด mirrored

```bash
ssh <user>@192.168.21.106 -p 2222
```

| ผู้ใช้ | เครื่อง/แอป | Terminal | IP ที่ `who` แสดง |
|---|---|---|---|
| `pichayachai` | macOS, Terminal | pts/3 | 192.168.21.102 |
| `chanon` | iPadOS, WebSSH | pts/4 | 192.168.21.116 |
| `sahasap` | Android, Termius | pts/5 | 192.168.21.108 |

## วิธีที่ทำ

1. ลง Ubuntu 22.04 บน WSL2 แล้วติดตั้ง `openssh-server`
2. สร้างผู้ใช้ตามชื่อสมาชิก
3. เปลี่ยนพอร์ตเป็น 2222 ที่ `ssh.socket` (Ubuntu 22.04 เปิด sshd ผ่าน socket)
4. ตั้ง `networkingMode=mirrored` ใน `.wslconfig` แล้ว `wsl --shutdown` เพื่อให้เครื่องอื่นในวง Wi-Fi เข้าถึง WSL
5. เปิดพอร์ต 2222 ทั้งกฎขาเข้าของ Windows Firewall และกฎ Hyper-V Firewall
6. แต่ละคน ssh จากแอปของตัวเอง แล้วรัน `whoami` และ `who`

```bash
# ข้อ 2
sudo adduser pichayachai
sudo adduser chanon
sudo adduser sahasap

# ข้อ 3
mkdir -p /etc/systemd/system/ssh.socket.d
cat > /etc/systemd/system/ssh.socket.d/listen.conf <<'EOF'
[Socket]
ListenStream=
ListenStream=2222
EOF
systemctl daemon-reload
systemctl restart ssh.socket ssh
```

## ผลการทดสอบ

`who` บนเซิร์ฟเวอร์แสดงทั้งสามคนที่เชื่อมต่อพร้อมกัน พร้อม IP ต้นทางของแต่ละเครื่อง

![ผลลัพธ์ who บนเซิร์ฟเวอร์](imgs/server-who.png)

**pichayachai** · macOS (Terminal)

![pichayachai บน macOS](imgs/pichayachai-who.png)

**chanon** · iPadOS (WebSSH)

![chanon บน iPadOS](imgs/chanon-who.png)

**sahasap** · Android (Termius)

![sahasap บน Android](imgs/sahasap-who.jpg)

## สมาชิกกลุ่ม CTUK

| ชื่อ | รหัส | เว็บ |
|---|---|---|
| Pichayachai Kladprom | 6630200438 | [Github Page](https://pichayachai-klad.github.io/Lets-collab) |
| Chanon Sirisuk | 6630200128 | [Github Page](https://chanon-git-hub.github.io/Lets-collab) |
| Sahasap Photikham | 6630200616 | [Github Page](https://salmon645.github.io/Lets-collab) |
