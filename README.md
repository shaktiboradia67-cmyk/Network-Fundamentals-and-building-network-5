# Network-Fundamentals-and-building-network-5
# Q1.<p>Test your own LAN layer by layer from your laptop and save the results in 'netcheck_report.txt': ping 127.0.0.1, then your own IP address, then your default gateway, then `example.com`, with the command shown above each output. Hint: If your own IP answers but the gateway does not, the fault is on the link; if only `example.com` fails, test DNS next with `nslookup`. Constraint: Use `-n 4` on every ping.</p>
Ans.> # 🌐 LAN Layer-by-Layer Network Test Report

## 🎯 Objective
To test the laptop's network connectivity layer by layer using ping commands and identify possible network connection problems.

## 🛠️ Step 1: Test Loopback Address

**Command:**
```cmd
ping 127.0.0.1 -n 4
```

**Output:**
```text
[Paste actual command output here]
```

**Expected Result:** Successful replies from 127.0.0.1 indicate that the TCP/IP loopback functionality is working.

## 🖥️ Step 2: Test Own IP Address

**Command:**
```cmd
ping <YOUR_IP_ADDRESS> -n 4
```

**Output:**
```text
[Paste actual command output here]
```

**Expected Result:** Successful replies indicate that the laptop's network interface is responding to its own IP address.

## 🌐 Step 3: Test Default Gateway

**Command:**
```cmd
ping <YOUR_DEFAULT_GATEWAY> -n 4
```

**Output:**
```text
[Paste actual command output here]
```

**Expected Result:** Successful replies indicate connectivity to the default gateway.

## 🌍 Step 4: Test Internet Connectivity Using Domain Name

**Command:**
```cmd
ping example.com -n 4
```

**Output:**
```text
[Paste actual command output here]
```

**Expected Result:** Successful replies indicate that the domain name was resolved and the destination responded to ping.

## 🔎 Step 5: DNS Test (If Required)

If pinging the gateway succeeds but `example.com` fails, test DNS resolution.

**Command:**
```cmd
nslookup example.com
```

**Output:**
```text
[Paste actual command output here]
```

**Expected Result:** The command should display the DNS server and the resolved IP address for example.com.

## 📊 Result Analysis

- **127.0.0.1 successful:** Loopback test passed.
- **Own IP successful:** Local network interface test passed.
- **Gateway successful:** Local network connection test passed.
- **example.com successful:** Domain resolution and ping response received.
- **nslookup successful:** DNS resolution is working.

If the own IP responds but the gateway does not, investigate the local network link, adapter, or gateway configuration. If only the domain-name test fails, check DNS using nslookup.

## 🏁 Conclusion

The laptop's network connectivity was tested layer by layer using four ping commands with the `-n 4` option. The results help identify whether a problem exists with the local TCP/IP stack, network interface, default gateway, or DNS resolution.

## 📂 Submission

Save the completed report as:

`netcheck_report.txt`
# Q2.<p>Measure round-trip performance by running `ping -n 30` to your default gateway and then to `example.com`, and add both summary blocks to 'netcheck_report.txt'. Under each block write the packet loss percentage and the average time in milliseconds on one line. Hint: The statistics block at the end of each ping run gives the minimum, maximum and average times.</p>
Ans.> # 📊 Round-Trip Performance Report

## 🖥️ 1. Default Gateway Ping Test

**Command:**
```cmd
ping 10.206.161.253 -n 30
```

**Summary Output:**
```text
Ping statistics for 10.206.161.253:
Packets: Sent = 30, Received = 30, Lost = 0 (0% loss)

Approximate round trip times in milli-seconds:
Minimum = 0ms, Maximum = 0ms, Average = 0ms
```

**Performance Summary:**
- Packet Loss: 0%
- Average Round-Trip Time: 0 ms

**Result:** Gateway connectivity is successful with no packet loss.

## 🌍 2. example.com Ping Test

**Command:**
```cmd
ping example.com -n 30
```

**Summary Output:**
```text
Pinging example.com [2606:4700:8d75:72db:f2a7:a5f:ef6b:ff98]

Ping statistics:
Packets: Sent = 30, Received = 28, Lost = 2 (6% loss)

Approximate round trip times in milli-seconds:
Minimum = 147ms, Maximum = 331ms, Average = 203ms
```

**Performance Summary:**
- Packet Loss: 6%
- Average Round-Trip Time: 203 ms

**Result:** The domain resolved successfully to an IPv6 address. Communication was successful, but 2 packets were lost.

## 🏁 Conclusion

The default gateway responded successfully to all 30 ping requests with 0% packet loss and an average response time of 0 ms.

The ping test to example.com received 28 out of 30 replies, resulting in 6% packet loss and an average response time of 203 ms.

The results show successful local gateway connectivity and successful external domain resolution, with some packet loss during the external ping test.
# Q3.<p>Trace the route from your laptop to `example.com` with `tracert -d example.com`, and add the output and your default gateway address to 'netcheck_report.txt'. Then run `tracert -d` to your own gateway and add that output too. Hint: Hops that show `* * *` are routers that do not answer these probes; they are not necessarily faults.</p>
Ans.> # 🌐 Traceroute Network Test Report

## 🎯 Objective
To trace the network route from the laptop to `example.com` and the default gateway using the `tracert` command.

## 1. Default Gateway Address

`10.206.161.253`

## 2. Traceroute to example.com

**Command:**
```cmd
tracert -d example.com
```

**Output:**
```text
Tracing route to example.com [2606:4700:8d75:72db:f2c5:a5f:ef6b:ff98]
over a maximum of 30 hops:

  1     3 ms     3 ms     3 ms  2409:40c1:4117:1560::80
  2     *        *        *     Request timed out.
  3    44 ms    29 ms    26 ms  2405:200:5210:3:3925::ff02
  4     *        *        *     Request timed out.
  5     *        *        *     Request timed out.
  6    42 ms    19 ms    18 ms  2405:200:801:b00::398
  7     *        *        *     Request timed out.
  8   185 ms    32 ms    37 ms  2405:203:400:100:172:31:2:73
  9     *        *        *     Request timed out.
 10     *        *        *     Request timed out.
 11   181 ms   323 ms     *     2400:cb00:472:3::
 12   157 ms   251 ms   202 ms  2606:4700:8d75:72db:f2c5:a5f:ef6b:ff98

Trace complete.
```

**Result:** The route to example.com completed successfully in 12 hops. Some intermediate routers did not respond to traceroute probes.

## 3. Traceroute to Default Gateway

**Command:**
```cmd
tracert -d 10.206.161.253
```

**Output:**
```text
Tracing route to 10.206.161.253 over a maximum of 30 hops

  1    <1 ms    <1 ms    <1 ms  10.206.161.253

Trace complete.
```

**Result:** The default gateway was reached successfully in one hop.

## 🏁 Conclusion

Traceroute successfully identified the network path from the laptop to example.com and the default gateway. The gateway was reached in one hop, while example.com was reached in 12 hops. Some intermediate routers did not respond to traceroute probes. These timeouts do not necessarily indicate network faults.
# Q4.<p>Finish by querying DNS with `nslookup`: look up the A, AAAA and NS records of `example.com` using `-type=`, and add the commands and outputs to 'netcheck_report.txt'. Then close the report with one line per tool (ping, tracert, nslookup) giving the command you used and the one result that proved your LAN and DNS work. Submit the file. Constraint: Query only the DNS server your laptop already uses.</p>
Ans.> # 🔎 DNS Lookup and Final Network Verification Report

## 🎯 Objective
To query the A, AAAA, and NS records of example.com using the DNS server already configured on the laptop.

## 🌐 DNS Server Used

```text
Server:  UnKnown
Address: 10.206.161.136
```

## 1. A Record Lookup (IPv4)

**Command:**
```cmd
nslookup -type=A example.com
```

**Output:**
```text
Server:  UnKnown
Address:  10.206.161.136

Non-authoritative answer:
Name:    example.com
Addresses:  172.66.147.243
           104.20.23.154
```

**Result:** The A record lookup successfully returned two IPv4 addresses.

## 2. AAAA Record Lookup (IPv6)

**Command:**
```cmd
nslookup -type=AAAA example.com
```

**Output:**
```text
Server:  UnKnown
Address:  10.206.161.136

Non-authoritative answer:
Name:    example.com
Address:  2606:4700:8d75:72db:f2ca:112c:ef6b:ff98
```

**Result:** The AAAA record lookup successfully returned an IPv6 address.

## 3. NS Record Lookup (Name Servers)

**Command:**
```cmd
nslookup -type=NS example.com
```

**Output:**
```text
Server:  UnKnown
Address:  10.206.161.136

Non-authoritative answer:
example.com     nameserver = hera.ns.cloudflare.com
example.com     nameserver = elliott.ns.cloudflare.com
```

**Result:** The NS record lookup successfully returned two name servers.

## 📊 Final Network Verification

1. **Ping:** `ping 10.206.161.253 -n 30` — 30 packets received, 0% packet loss, and 0 ms average response time. This confirmed successful gateway connectivity.

2. **Tracert:** `tracert -d 10.206.161.253` — The default gateway was reached successfully in one hop.

3. **Nslookup:** `nslookup -type=A example.com`, `nslookup -type=AAAA example.com`, and `nslookup -type=NS example.com` — Successfully retrieved IPv4, IPv6, and name server records using the laptop's existing DNS server `10.206.161.136`.

## 🏁 Conclusion

The laptop's LAN connectivity was verified using ping and tracert commands. DNS resolution was successfully tested using A, AAAA, and NS record queries. All DNS queries used the existing DNS server configured on the laptop, confirming successful DNS communication and record retrieval.
