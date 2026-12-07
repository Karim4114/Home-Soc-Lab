# Home SOC Lab

I built a small enterprise network from scratch in VirtualBox (one Windows PC, 16GB of RAM, nothing fancy), then attacked it, caught myself attacking it, patched the hole, and attacked it again to make sure the patch actually held.

I wanted something I could point to that isn't just "I watched a course and got a certificate" but "I did the thing, it broke the way real things break, and here's the proof." So this is that: a firewall, a domain controller, a SIEM, and an attacker box, all talking to each other on an isolated network, plus the full attack → detect → harden → verify loop with screenshots at every step.

---

## What's running

```
                         ┌───────────────────────────┐
                         │        OPNsense            │
                         │   Firewall / Router        │
                         │   LAN: 192.168.10.1/24     │
                         │   DHCP: .100 - .200        │
                         └─────────────┬───────────────┘
                                       │
                     Internal Network "labnet" (VirtualBox)
                                       │
        ┌──────────────────┬──────────┴──────────┬──────────────────┐
        │                  │                     │                  │
┌───────┴────────┐ ┌────────┴────────┐  ┌─────────┴────────┐
│     DC01        │ │     Wazuh       │  │      Kali        │
│ Windows Server  │ │ Ubuntu 24.04    │  │ Kali Linux 2026.3 │
│ 2022 - AD DC    │ │ SIEM / Manager  │  │ Attacker box      │
│ 192.168.10.10   │ │ 192.168.10.20   │  │ 192.168.10.50     │
│ domain: lab.local│ │ dashboard :443  │  │ (static IP)       │
└─────────────────┘ └─────────────────┘  └───────────────────┘
```

| VM | What it does | OS | IP |
|---|---|---|---|
| OPNsense | Firewall / router for the whole lab | OPNsense | 192.168.10.1 |
| DC01 | Domain controller, the box I'm attacking | Windows Server 2022 | 192.168.10.10 |
| Wazuh | SIEM, watches DC01 and raises alerts | Ubuntu 24.04 | 192.168.10.20 |
| Kali | Me, basically. Attacker box | Kali Linux 2026.3 | 192.168.10.50 |

Everything sits behind its own internal VirtualBox network (`labnet`), isolated from my actual home network, since I didn't want any of this touching the real world.

---

## 1. Getting Kali talking to the network

First thing, Kali needed a fixed IP so it wasn't jumping around on DHCP every time I rebooted it:

```bash
sudo nmcli con mod "Wired connection 1" \
  ipv4.addresses 192.168.10.50/24 \
  ipv4.gateway 192.168.10.1 \
  ipv4.dns 192.168.10.1 \
  ipv4.method manual
sudo nmcli con up "Wired connection 1"
```

![Kali static IP configuration](screenshots/01-kali-network-config.jpg)

---

## 2. Recon: what's actually on this box?

Pointed nmap at the domain controller to see what it's exposing:

```bash
sudo nmap -sV -O 192.168.10.10
```

Came back as a **Windows Server 2022** box (build 20348), and the ports were exactly what you'd expect from a domain controller:

| Port | Service |
|---|---|
| 53 | DNS |
| 135 | RPC |
| 139 | NetBIOS |
| 445 | SMB |
| 464 | Kerberos password change |

Port 445 (SMB) is the usual way in for credential attacks, so that's what I went after next.

![nmap service/OS scan of DC01](screenshots/02-nmap-recon.jpg)

---

## 3. Attacking it

First try, I reached for Hydra, since it's the one everyone starts with:

```bash
hydra -l alice -P wordlist.txt smb://192.168.10.10
```

Flat-out refused to connect. Took me a minute to figure out why: turns out Hydra's SMB module only speaks the old SMB1 protocol, and Windows Server 2022 doesn't allow SMB1 by default anymore. Good security practice getting in the way of my attack, which, fair. (There was also a side-quest here where DC01's network profile had flipped to "Public," which silently blocks the SMB firewall rules, and it fixed itself once Windows noticed it was actually on a domain.)

![Hydra blocked by SMB1-only limitation](screenshots/03-hydra-blocked-smb1.jpg)

So I switched to **NetExec** (`nxc`), which is basically what everyone actually uses now instead of Hydra for this kind of thing:

```bash
nxc smb 192.168.10.10 -u alice -p wordlist.txt
```

This worked immediately: identified the box (`Windows Server 2022 Build 20348`, domain `lab.local`) and started running through the password list. Red for every wrong guess, and then:

**`alice : LabUser2026`**, green, cracked.

![NetExec cracks alice's password over SMB](screenshots/04-netexec-credential-crack.jpg)

---

## 4. Catching myself in Wazuh

This is the part I actually cared about most. Not that I could crack a weak password (anyone can, that's the point), but whether I'd actually *see* it happening if I were defending this box instead of attacking it.

![Wazuh overview dashboard](screenshots/05-wazuh-overview-dashboard.jpg)

Went into Threat Hunting → Events and filtered on rule `60122` ("Logon Failure, Unknown user or bad password"). Every failed attempt from the NetExec run was sitting right there, and clicking into one event gave me everything I'd need to actually respond to this for real:

- **Where it came from:** `192.168.10.50`, my own Kali box, correctly flagged
- **What it was hitting:** `192.168.10.10` (DC01)
- **How:** NTLM auth, logon type 3 (network logon)
- **Why it failed:** NTSTATUS `0xc000006d`, bad username or password

![Wazuh event detail attributing the attack to Kali's IP](screenshots/06-wazuh-detection-event-detail.jpg)

That's the whole point of a SIEM, right there: the timestamps line up exactly with my attack, and the source IP is unambiguous. No guessing.

---

## 5. Fixing the actual problem

The real issue isn't "Wazuh saw it." It's that the account had a weak password and nothing was stopping unlimited guesses. So I tightened DC01's policy:

```powershell
net accounts /minpwlen:12 /uniquepw:5
net accounts /lockoutthreshold:5 /lockoutduration:15 /lockoutwindow:15
```

| Setting | Value | What it's actually for |
|---|---|---|
| Minimum password length | 12 | Makes brute-forcing slower/more expensive |
| Password history | 5 | Can't just cycle back to an old password |
| Lockout threshold | 5 bad attempts | Caps how many guesses an attacker gets |
| Lockout duration/window | 15 min | Buys time, kills automated attacks |

---

## 6. Doing it again, to make sure it actually worked

This is the step I think matters most and that most "I did a lab" write-ups skip: I didn't just apply a setting and call it done. I ran the exact same attack again.

After 5 wrong guesses, the account locked, and then even the *correct* password got rejected, because the account was now locked out entirely:

```
SMB  192.168.10.10  445  DC01  [-] lab.local\alice:Password1    STATUS_LOGON_FAILURE
SMB  192.168.10.10  445  DC01  [-] lab.local\alice:Welcome1     STATUS_LOGON_FAILURE
SMB  192.168.10.10  445  DC01  [-] lab.local\alice:Summer2024   STATUS_LOGON_FAILURE
SMB  192.168.10.10  445  DC01  [-] lab.local\alice:alice123     STATUS_LOGON_FAILURE
SMB  192.168.10.10  445  DC01  [-] lab.local\alice:WrogGuss1    STATUS_LOGON_FAILURE
SMB  192.168.10.10  445  DC01  [-] lab.local\alice:WrongGuess2  STATUS_ACCOUNT_LOCKED_OUT
SMB  192.168.10.10  445  DC01  [-] lab.local\alice:LabUser2026  STATUS_ACCOUNT_LOCKED_OUT
```

![Second attack blocked by account lockout, fix verified](screenshots/07-hardening-verified-lockout.jpg)

Same attack, same wordlist, same attacker box, and this time it just... doesn't work. That's the proof I wanted. Not "I changed a setting," but "I broke it, fixed it, and broke it again to check my own fix."

---

## 7. Wrapping it up

I snapshotted each VM at the milestones so I can roll back to any stage later and re-demo it without rebuilding anything:

- **DC01:** `01-base-install` → `02-opnsense-ready` → `03-ad-domain-ready` → `04-hardened-and-tested`
- **Kali:** `01-kali-configured` → `02-attack-completed`

Then shut everything down cleanly (ACPI shutdown, not a hard power-off), attacker first and the firewall last: **Kali → DC01 → Wazuh → OPNsense**.

---

## What this actually proves I can do

- Design and stand up a small network (firewall, DC, SIEM, attacker box) on isolated internal networking
- Stand up Active Directory and troubleshoot the Windows networking/firewall quirks that come with it
- Do basic recon with nmap and read the results for what they mean
- Run a real credential attack with Hydra and NetExec, and actually debug it when a tool doesn't work (instead of giving up)
- Use a SIEM to detect and attribute an attack, not just install it and leave it idle
- Apply Windows hardening that maps directly to a specific attack
- Verify a fix by attacking again, instead of assuming it worked
