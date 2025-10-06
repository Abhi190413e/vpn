Perfect 👍 — here’s the **GitHub-ready Markdown version**, fully formatted with syntax highlighting, emoji headers, and clean sections for direct copy-paste into your README or documentation.

---

````markdown
# 🔒 VPN Traffic Verification & Research Summary

## 🧠 Overview  
This document summarizes how I verified that my internet traffic was securely routed through **ProtonVPN** using terminal commands on macOS.  
It also includes research on VPN encryption, privacy features, benefits, limitations, and how to confirm that the VPN tunnel is truly encrypted.

---

## 🧩 Using ProtonVPN  

After connecting to ProtonVPN, the objectives were to:
1. Confirm that the **VPN tunnel is active**.  
2. Ensure that **all traffic is routed through the VPN**.  
3. Verify that the **connection is encrypted and private**.

---

## 🧰 Commands and Their Purpose

| Command | Purpose | Example Output | Explanation |
|----------|----------|----------------|--------------|
| `ifconfig` | Lists all network interfaces. | `utun4: flags=8051<UP,POINTOPOINT,RUNNING,MULTICAST> ... inet 10.2.0.2` | The `utun4` interface indicates an active VPN tunnel created by ProtonVPN. |
| `netstat -rn \| grep default` | Checks the default routing table. | `default 10.2.0.1 UGSc utun4` | Shows that all internet traffic is routed through the VPN tunnel instead of the local adapter (e.g., `en0`). |
| `curl ifconfig.me` | Displays your public IP. | `185.159.157.5` | Confirms your IP matches ProtonVPN’s server (not your real ISP). |
| `curl https://ipinfo.io` | Gives IP details and location. | `Country: Switzerland, Org: ProtonVPN AG` | Verifies that your external IP and location are associated with ProtonVPN. |

✅ **Example Result:**  
> When connected to a ProtonVPN server in **Switzerland**, my public IP appeared as **185.159.157.5**, and the ISP was listed as **ProtonVPN AG**, confirming that all outbound traffic was tunneled securely through the VPN.

---

## 🔐 Research: VPN Encryption and Privacy Features

ProtonVPN (and most modern VPNs) uses strong cryptographic protocols to secure data transmission:

| Feature | Description |
|----------|--------------|
| **Encryption** | ProtonVPN uses **AES-256-bit encryption**, a military-grade cipher that protects your traffic from interception. |
| **Tunneling Protocols** | Supports **OpenVPN**, **IKEv2/IPsec**, and **WireGuard**, providing a balance between speed, stability, and security. |
| **Perfect Forward Secrecy (PFS)** | Ensures that new encryption keys are generated for every session, so even if one key is compromised, past sessions remain secure. |
| **No-Logs Policy** | ProtonVPN does **not** store or monitor user activity or connection data. |
| **DNS Leak Protection** | Routes all DNS queries through encrypted ProtonVPN servers to prevent DNS leaks. |
| **Kill Switch** | Automatically blocks all network traffic if the VPN connection drops, preventing unencrypted data exposure. |

---

## 🌐 Confirming Traffic is Encrypted

To verify that all traffic is encrypted and routed through ProtonVPN:

### 1. **Check Active Interface**
```bash
ifconfig
````

Look for an interface like `utun4` with an internal VPN IP (e.g., `10.2.0.2`).
This indicates an encrypted VPN tunnel is active.

### 2. **Check Routing Table**

```bash
netstat -rn | grep default
```

If the result shows `utun4`, it confirms all internet traffic is routed through the VPN.

### 3. **Verify Public IP**

```bash
curl ifconfig.me
```

If the IP matches ProtonVPN’s server (not your real ISP), your traffic is masked.

### 4. **Traceroute Test**

```bash
traceroute 8.8.8.8
```

The first hops should belong to ProtonVPN, not your ISP’s network.

### 5. **DNS Leak Test**

Visit [https://dnsleaktest.com](https://dnsleaktest.com) → ensure all DNS servers are ProtonVPN’s.

---

## 📈 Benefits of VPNs

| Benefit                        | Description                                                        |
| ------------------------------ | ------------------------------------------------------------------ |
| **Privacy**                    | Hides your real IP and location from websites, trackers, and ISPs. |
| **Encryption**                 | Secures data on public Wi-Fi and prevents eavesdropping.           |
| **Geo-Freedom**                | Access region-restricted websites and streaming services.          |
| **Protection from Throttling** | ISPs cannot monitor or throttle your specific traffic.             |

---

## ⚠️ Limitations of VPNs

| Limitation             | Description                                                             |
| ---------------------- | ----------------------------------------------------------------------- |
| **Speed Reduction**    | Encryption introduces slight overhead, sometimes reducing speed.        |
| **Server Dependency**  | Speed and stability vary depending on the chosen VPN server.            |
| **No Total Anonymity** | VPNs hide IPs, but sites can still use cookies or browser fingerprints. |
| **Trust Factor**       | Users must trust the VPN provider to honor their no-logs policy.        |

---

## ✅ Summary Conclusion

By verifying the **routing table (`netstat -rn`)**, **network interface (`ifconfig`)**, and **public IP (`curl ifconfig.me`)**, I confirmed that all traffic was securely routed through **ProtonVPN’s encrypted tunnel (`utun4`)**.

> **Example Verified Setup:**
>
> * **VPN Server:** Switzerland 🇨🇭
> * **Public IP:** `185.159.157.5`
> * **Interface:** `utun4`
> * **Protocol:** WireGuard
> * **Status:** ✅ Encrypted & Secure Traffic

---

```

---

Would you like me to add a **"Usage Script" section** with a one-line shell script that automatically runs all these checks and prints “VPN Secure ✅” or “VPN Not Active ⚠️”?
```
