# 🛰️ Active Reconnaissance | TryHackMe Writeup

![Room banner](images/01-room-banner.png)

> Passive recon watches from the shadows. Active recon knocks on the door, and the door remembers who knocked.

**Path:** Jr Penetration Tester → Network Reconnaissance
**Tools:** Browser DevTools, `ping`, `traceroute`, `telnet`, `nc`

⚠️ Active recon sends traffic straight to the target and can be logged. Only run it against systems you own or are authorised to test.

---

## 1. 🌐 The web browser: read what the server hands you

Everything a page runs client-side is yours to read.

1. Open the website linked in the task.
2. Open DevTools (`F12` or `Ctrl+Shift+I`).
3. Go to **Sources** (**Debugger** in Firefox) and open `script.js`.
4. Scroll to the `questions` object and find the last numbered entry.

![script.js in DevTools](images/02-devtools-script.png)

The numbering ends at **8**. The script even stores the correct option for each question, which is why secrets never belong in client-side code.

**Total number of questions:** `8`

![Accepted answer](images/03-devtools-answer.png)

---

## 2. 📡 Ping: is anyone there?

`ping` sends an ICMP Echo Request and waits for an Echo Reply. Read the manual first:

```bash
man ping
```

![ping man page and answers](images/04-ping-man-page.png)

`-s` sets the number of data bytes. The default is 56, and the 8-byte ICMP header makes it 64.

| Question | Answer |
|---|---|
| Option to set the data size | `-s` |
| ICMP header size in bytes | `8` |
| Does Windows Firewall block ping by default? | `Y` |

No reply does not always mean the host is down. A firewall may simply be dropping the request.

Now knock ten times:

```bash
ping -c 10 10.48.132.240
```

![Ten ping replies](images/05-ping-replies.png)

Ten sent, ten received, 0% packet loss. The target is alive.

**Replies received:** `10`

---

## 3. 🗺️ Traceroute: map the road

`traceroute` sends packets with a TTL of 1, then 2, then 3. Each router that drops an expired packet can reply with an ICMP "Time Exceeded" message, revealing itself one hop at a time.

```bash
traceroute tryhackme.com
```

The questions use the two sample outputs in the room, **Traceroute A** and **Traceroute B**. Find the destination line, then read the hop just above it.

| Question | Answer |
|---|---|
| Last hop before the destination (A) | `100.92.9.83` |
| Last hop before the destination (B) | `99.83.89.19` |
| Routers before the destination in B (destination on line 26) | `25` |

![Traceroute answers](images/06-traceroute-answers.png)

The two samples end at different last hops: routes to the same site can change.

---

## 4. 📞 Telnet: make the server introduce itself

Telnet sends plain text over TCP, so it can speak HTTP by hand. Use the VM from the ping task, replacing `MACHINE_IP` with its address:

```bash
telnet MACHINE_IP 80
```

Once connected, type the following and press `Enter` twice:

```http
GET / HTTP/1.1
Host: telnet
```

Look for the `Server:` header in the response.

| Question | Answer |
|---|---|
| Server name | `Apache` |
| Server version | `2.4.61` |

![Telnet answers](images/07-telnet-answers.png)

---

## 5. 🔌 Netcat: listen for the banner

Some services announce themselves the moment you connect. Port 21 (FTP) is one of them.

```bash
nc 10.48.129.159 21
```

![Netcat command](images/08-netcat-command.png)

Read the version from the welcome banner.

**Server version:** `0.17`

![Netcat answer](images/09-netcat-answer.png)

---

## 🧠 Takeaways

| Tool | What it reveals |
|---|---|
| DevTools | Client-side code and data |
| `ping` | Whether a host answers |
| `traceroute` | The path to the target |
| `telnet` | Service details from a manual request |
| `nc` | Service banners |

**Defender's view:** hide version banners, keep secrets out of client-side code, replace Telnet with SSH for remote access, and monitor for probing.

A few small questions, and a silent machine starts telling its story.

*Lab IP addresses change with each deployment.*
