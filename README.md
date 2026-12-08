# SOC-Home-Lab-SSH-Authentication-Investigation
Cybersecurity project demonstrating Linux log analysis, network testing and incident investigation.

The objective was to demonstrate practical exposure to **security monitoring, log analysis, and incident investigation** by analysing authentication events recorded on an Ubuntu Server.

## 1. Lab Environment

| Machine | IP Address | Role |
|---|---|---|
| Kali Linux | `192.168.16.128` | Testing machine |
| Ubuntu Server | `192.168.16.130` | Monitored server |

**Virtualisation:** VMware Workstation  
**Network:** Host-only  
**Protocol:** SSH (TCP Port 22)  

Both virtual machines were configured on an isolated virtual network. Kali Linux was used to simulate unsuccessful authentication attempts against Ubuntu Server.

## 2. Objective

- Generate simulated failed SSH authentication attempts.
- Identify and analyse authentication failures in Linux security logs.
- Determine the source IP address and targeted account.
- Check whether successful password authentication occurred.
- Document findings and identify potential security implications.

## 3. Investigation Process

### Step 1 — Network Connectivity

Before generating authentication events, network connectivity between the virtual machines was verified using:

```bash
ping -c 4 192.168.16.130
```

**Result:** 4 packets transmitted, 4 received, 0% packet loss.

This confirmed that the testing machine could communicate with the Ubuntu Server.

### Step 2 — Simulated SSH Authentication Attempts

From the testing machine, an SSH connection was initiated using:

```bash
ssh ubuntu@192.168.16.130
```

Incorrect passwords were deliberately entered to generate failed authentication events.

### Step 3 — Security Log Analysis

On Ubuntu Server, SSH authentication logs were examined using:

```bash
sudo journalctl -u ssh --since "30 minutes ago" --no-pager
```

The logs contained unsuccessful authentication attempts targeting the `ubuntu` account.

To filter the logs for failed and successful password authentication events, the following command was used:

```bash
sudo journalctl -u ssh --since "30 minutes ago" --no-pager | grep -E "Failed password|Accepted password"
```

The filtered results showed failed password attempts without any successful password authentication events in the selected timeframe.

## 4. Investigation Findings

| Finding | Result |
|---|---|
| Source IP | `192.168.16.128` |
| Destination IP | `192.168.16.130` |
| Target Account | `ubuntu` |
| Service | SSH (TCP Port 22) |
| Failed Login Events | 2 confirmed in captured logs |
| Successful Password Logins | None observed in filtered results |

### Source IP Analysis

The SSH authentication logs identified `192.168.16.128` as the source IP address associated with the failed login attempts.

However, the authentication logs alone do not establish the operating system or identity of the connecting device.

Within the controlled lab environment, the source IP address was assigned to the Kali Linux virtual machine used to generate the simulated activity.

### Authentication Analysis

Two failed password authentication events were confirmed in the captured evidence.

No successful password authentication events were identified in the filtered results for the selected investigation window.

However, this does not rule out successful authentication through other methods or outside the investigated timeframe.

The available evidence confirms unsuccessful SSH authentication attempts but does not independently establish malicious intent.

## 5. Evidence

### Failed SSH Authentication Attempts

![SSH Authentication Logs](Failed%20login%20attempts.png)

*Figure 1: Ubuntu Server SSH authentication logs showing failed password attempts from source IP address 192.168.16.128.*



![SSH Authentication Logs](30min%20log%20Filtered%20-%20Failed%20passwords%26Accepted%20passwords%20.png)

*Figure 2: Ubuntu Server SSH authentication logs filtered by failed & successful authentication events within a 30 minute timeframe.*

## 6. Standard security practices for Production environment 

In a production environment, repeated failed SSH authentication attempts could indicate password-guessing activity or legitimate login errors.

Recommended security measures include:

- Monitor repeated SSH authentication failures.
- Investigate unfamiliar or unexpected source IP addresses.
- Review multiple failed attempts followed by successful authentication events.
- Correlate authentication events with other available security logs.
- Consider SSH key-based authentication and appropriate access restrictions.
- Configure alerts for unusual authentication patterns.

## 7. Lessons Learned

Through this project, I gained practical exposure to:

- Configuring virtual machines using VMware Workstation.
- Establishing connectivity within an isolated network.
- Understanding SSH authentication.
- Investigating Linux authentication logs using `journalctl`.
- Identifying failed login attempts, timestamps and source IP addresses.
- Documenting findings and recommending security measures.

## 8. Conclusion

This project demonstrated how SSH authentication logs can be examined to identify and investigate failed login attempts.

The investigation confirmed two failed authentication events originating from a known IP address within the controlled lab environment.

It also highlighted the importance of distinguishing between information directly supported by security logs and conclusions that require additional evidence.

**Disclaimer:** All activity was intentionally simulated within an isolated virtual environment for educational purposes.
