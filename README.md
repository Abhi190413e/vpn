

# 🔒 VPN Traffic Verification & Research Summary

## 🧠 Overview

This document summarizes how I verified that my internet traffic was securely routed through **ProtonVPN** using terminal commands on macOS. It also includes research on VPN encryption, privacy features, benefits, and limitations.

---

## 🧩 Using ProtonVPN

After connecting to ProtonVPN, the goal was to ensure that:

1. The VPN tunnel was **active**.
2. All traffic was being **routed through the VPN interface**.
3. The connection was **encrypted** and **privacy-protected**.

---

## 🧰 Commands and Their Purpose

| Command                  | Purpose                        | Example Output                                                          | Explanation                                                                |                                                                                                              |
| ------------------------ | ------------------------------ | ----------------------------------------------------------------------- | -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| `ifconfig`               | Lists all network interfaces.  | `utun4: flags=8051<UP,POINTOPOINT,RUNNING,MULTICAST> ... inet 10.2.0.2` | The `utun4` interface indicates an active VPN tunnel created by ProtonVPN. |                                                                                                              |
| `netstat -rn             | grep default`                  | Checks the default routing table.                                       | `default 10.2.0.1 UGSc utun4`                                              | Shows that all internet traffic is routed through the VPN tunnel instead of the local adapter (e.g., `en0`). |
| `curl ifconfig.me`       | Displays your public IP.       | `185.159.157.5`                                                         | Confirms your IP matches ProtonVPN’s server (not your real ISP).           |                                                                                                              |
| `curl https://ipinfo.io` | Gives IP details and location. | `Country: Switzerland, Org: ProtonVPN AG`                               | Verifies that your external IP and location are associated with ProtonVPN. |                                                                                                              |

✅ Example result:

> When connected to a ProtonVPN server in **Switzerland**, my public IP appeared as **185.159.157.5**, and the ISP was listed as **ProtonVPN AG**, confirming that all outbound traffic was tunneled securely through the VPN.

---

## 🔐 Research: VPN Encryption and Privacy Features

ProtonVPN (and most modern VPNs) uses strong cryptographic protocols to secure data transmission:

| Feature                           | Description                                                                                                             |
| --------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| **Encryption**                    | ProtonVPN uses **AES-256-bit encryption**, a military-grade cipher that protects your traffic from interception.        |
| **Tunneling Protocols**           | Supports **OpenVPN**, **IKEv2/IPsec**, and **WireGuard**, which provide speed, stability, and security.                 |
| **Perfect Forward Secrecy (PFS)** | Ensures that session keys are regenerated for each session — even if one key is compromised, past sessions remain safe. |
| **No-Logs Policy**                | ProtonVPN does not store or track user activity or connection data.                                                     |
| **DNS Leak Protection**           | All DNS requests are routed through encrypted ProtonVPN servers to prevent DNS exposure.                                |
| **Kill Switch**                   | Blocks all network traffic if the VPN connection unexpectedly drops, ensuring no unencrypted data leaks.                |

---

## 🌐 Confirming Traffic is Encrypted

To confirm traffic encryption:

1. **Check Interface Encryption:**
   Run `ifconfig` and confirm the active `utun` interface (e.g., `utun4`).
2. **Traceroute Test:**

   ```bash
   traceroute 8.8.8.8
   ```

   → The first hops should be ProtonVPN’s internal IPs, not your ISP’s.
3. **Packet Inspection:**
   Using tools like **Wireshark**, the packets appear **encrypted (unreadable)**, proving the VPN tunnel’s encryption is active.
4. **DNS Leak Test:**
   Visit [https://dnsleaktest.com](https://dnsleaktest.com).
   → All DNS servers should belong to ProtonVPN.

---

## 📈 Benefits of VPNs

| Benefit                        | Description                                                              |
| ------------------------------ | ------------------------------------------------------------------------ |
| **Privacy**                    | Hides your real IP and location from websites, trackers, and ISPs.       |
| **Encryption**                 | Secures your data on public Wi-Fi and prevents eavesdropping.            |
| **Geo-Freedom**                | Access region-restricted content (e.g., streaming services).             |
| **Protection from Throttling** | ISPs cannot see your activities, reducing targeted bandwidth throttling. |

---

## ⚠️ Limitations of VPNs

| Limitation             | Description                                                                            |
| ---------------------- | -------------------------------------------------------------------------------------- |
| **Speed Reduction**    | Encryption adds processing overhead; speed may decrease.                               |
| **Server Dependency**  | Performance varies based on server load and distance.                                  |
| **No Total Anonymity** | VPNs hide IPs, but websites may still track users via cookies or browser fingerprints. |
| **Trust Factor**       | You must trust your VPN provider not to log or misuse your data.                       |



