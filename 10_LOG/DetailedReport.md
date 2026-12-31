# Detailed EMAIL ROULETTE Report

For the security investigation activity, [EMAIL ROULETTE](https://malware-traffic-analysis.net/2016/07/07/index.html) traffic analysis exercise was chosen.

EMAIL ROULETTE
* Data Source: Network traffic capture (PCAP) from a malware infection scenario (Malware-Traffic-Analysis.net, dated 2016-07-06) and a dataset of six suspicious emails.︄
* Scenario: A security incident requiring the identification of the initial infection vector among the provided emails and the reconstruction of the subsequent network compromise.︋
* Objective: Figure out which of the six emails caused the infection traffic.

Tools used:
* Suricata
* Zeek
* Tshark
* CyberChef

## Step 1: alert analysis

The first tool used was Suricata,  firstly the command `suricata-update` was used to obtain the standard Suricata rules, then  with `suricata -r /pcaps/2016-07-07-traffic-analysis-exercise.pcap -l /out/incident-investigation` the offline analysis of the PCAP file was done.

By performing this analysis, different files were created, `fast.log` was pivotal for the analysis; `fast.log` is a Suricata text-based log file that records a single, concise line for every alert generated. It is designed to provide a quick and immediate overview of detected security events, without the extensive metadata found in `eve.json`.

In [fast.log](files/fast.log), multiple alerts were present, but the majority of them are of the type `SURICATA HTTP Response excessive header repetition` that is background noise related to normal browsing / advertising.

To declutter the alert view without losing information, the raw `fast.log` was aggregated with an `awk/uniq -c` pipeline that merges identical signature + direction pairs and reports their occurrence count.

The focus of the analysis was on the 11 remaining: [output 1](files/output_1.txt).

These were divided in three clusters:

Cluster 1:
*	`5 [1:2024035:6] ET MALWARE WS/JS Downloader Mar 07 2017 M1 | 172.16.1.126:49158 -> 184.107.174.122:80`
*	`5 [1:2022692:5] ET MALWARE JS/Nemucod requesting EXE payload 2016-03-31 | 172.16.1.126:49158 -> 184.107.174.122:80`
*	`4 [1:2023672:8] ET MALWARE JS/WSF Downloader Dec 08 2016 M4 | 184.107.174.122:80 -> 172.16.1.126:49158`
*	`4 [1:2023671:6] ET MALWARE JS/WSF Downloader Dec 08 2016 M3 | 184.107.174.122:80 -> 172.16.1.126:49158`
*	`4 [1:2022053:4] ET MALWARE Likely Evil EXE download from MSXMLHTTP non-exe extension M2 | 184.107.174.122:80 -> 172.16.1.126:49158`
*	`4 [1:2021954:3] ET MALWARE JS/Nemucod.M.gen downloading EXE payload | 184.107.174.122:80 -> 172.16.1.126:49158`
*	`4 [1:2014520:9] ET INFO EXE - Served Attached HTTP | 184.107.174.122:80 -> 172.16.1.126:49158`
*	`1 [1:2018959:6] ET INFO PE EXE or DLL Windows file download HTTP | 184.107.174.122:80 -> 172.16.1.126:49158`
*	`1 [1:2014819:5] ET INFO Packed Executable Download | 184.107.174.122:80 -> 172.16.1.126:49158`

Cluster 2:
*	`1 [1:2018582:14] ET ADWARE_PUP Miuref/Boaxxe Checkin | 172.16.1.126:49160 -> 185.118.67.195:80`

Cluster 3:
*	`1 [1:2018358:11] ET HUNTING GENERIC SUSPICIOUS POST to Dotted Quad with Fake Browser 1 | 172.16.1.126:49188 -> 90.149.107.130:80`

From these alert it can be observed that:
Cluster 1: `172.16.1.126` is the victim machine and it executed a malicious JavaScript/Windows Script File (JS/WSF) script. This script contacted the external IP `184.107.174.122` to download an executable file (EXE).

Cluster 2: second stage of the attack, (Checkin) indicates that the malware,⁮ once it runs on the victim,⁡ contacts the attacker to confirm that the infеction was succesful / asking for instructions.

Cluster 3: the (POST) indicates data exfiltration.

### Infection Timeline

The first malicious network activity was observed at **2016-07-06 00:12:05 UTC**, corresponding to the initial DNS resolution and HTTP requests to the Nemucod distribution server (Cluster 1). This timestamp represents the moment the JavaScript payload from the phishing email was executed on the victim machine.

## Step 2: Downloaded files

After unveiling the presence of the attack, the focus shifted to understanding which executable files were downloaded.

To do so, the usage of Zeek was needed, using the command: `zeek-cut -d ts uid id.orig_h id.resp_h method uri status_code < http.log | grep "184.107.174.122"` 5 HTTP transaction were found: [output 2](files/output_2.txt)

These transactions targeted a `/counter/` endpoint with sequential cache-busting parameters (random strings or numbers added to the end of a URL (as a query string) to force the browser, proxies, or CDNs to download a fresh copy of the resource directly from the server, rather than using a cached version, in this case:`rnd=01` to `rnd=05`). Whilst this indicates script activity,‌ it doesn't show the actual executable download.︆ To identify the downloaded payload,⁪ the analysis pivoted to Zeek's `files.log`.

`grep "184.107.174.122" files.log`: [output 3](files/output_3.txt)
It can be seen that the server delivered files with deceptive .png extensions, trying to evade security, but Zeek classified their type as `application/x-dosexec` (Windows executables) + one `text/x-php`, exposing them.

## Step 3: Identifying the Compromised Workstation
To provide a complete incident profile, the internal IP address `172.16.1.126` needed to be mapped to a specific machine. Zeek's `dhcp.log` was queried to retrieve host identification details, with the command `zeek-cut -m ts client_addr mac host_name < dhcp.log | grep "172.16.1.126"`: [output 4](files/output_4.txt)
 Discovering that the compromised workstation has the `MAC address 00:50:8b:ab:2e:3c` and the `hostname Chevotarevich-PC`


## Step 4: Exfiltration analysis

`grep "90.149.107.130" http.log`:  [output 5](files/output_5.txt)
From `http.log` for the `IP 90.149.107.130` (Cluster 3), there is a `POST` with:
* `Mozilla/4.0`: an old User-Agent  tipycal of malware to appear as legitimate, in this case it raised the Suricata alert "Fake Browser".
* Request Body Length: 432 byte the malware is sending data to the server.︆
* Response Body Length: 0 byte no connection after receiving the data.

In order to discover what data was exfiltrated, an attempt was made to decode the body of the HTTP request.
Using tshark the payload was extracted:
`tshark -r pcaps/2016-07-07-traffic-analysis-exercise.pcap -Y "ip.dst == 90.149.107.130 && http.request.method == POST" -T fields -e http.file_data -e data.data`
 [output 6](files/output_6.txt)
Using CyberChef an attempt to decode it was made:
![CyberChef 1](imgs/maliciousPayload.png)

The extracted payload was a hexadecimal string. Decoding it (first from hexadecimal, then from Base64, using CyberChef) did not yield readable plaintext: the result was a non-readable binary blob containing ASCII control characters (ENQ, BEL, BS, ACK).
⁯
So, the malware was actively sending data to the server (POST request).
To avoid detection by network security systems (which read unencrypted HTTP traffic), the malware compressed or encrypted the data, and then encoded it in Base64 so that it could be transmitted across the network without errors.

## Step 5: Second payload analysis

By doing `grep "185.118.67.195" http.log files.log`
[output 7](files/output_7.txt)
It can be seen that the victim requested a resource with a very long name and a dimension of 2.061.391 byte.

It confirms that there was a download of a secondary payload.


## Step 6: Identify the domain name

The `dns.log` file was inspected to determine if `184.107.174.122` had a domain name, with: `grep "184.107.174.122" dns.log`
[output 8](files/output_8.txt)
This search showed that **bapanivato.abjibapanichhatedi.org** is the domain name.


## Step 7: Finding the email

Of the 6 possible emails, only 2 had a `.zip` file in which the executable could be hidden:

The first, written in german and addressing ladies and gentlemen , and without any sense of urgency:

![Email 1](imgs/mal_mail1.png)

The second, addressing directly Nick Chevotarevich (dear Nick) warning him of a failed delivery:

![Email 2](imgs/mal_mail2.png)

As a first consideration, the FedEx mail seems a more probable candidate for being the cause of this attack.

To determine which was the one that caused the infection, the two emails were opened in notes, in order to have the text, and then the text corresponding of the `.zip` files was used as input for CyberChef, with `From Base64` and `Unzip`.

After performing this operation for both emails, the malicious one was identified:

**2016-07-05-1352-UTC.eml**

In its .zip file there was a script divided in multiple fragments, reunited at the end; the proof was found by looking at the fragments enumerated from 30 to 37:
* `k77(30, 'bapa')`
* `k77(31, 'nivato')`
* `k77(32, '.a')`
* `k77(33, 'bjibap')`
* `k77(34, 'anic')`
* `k77(35, 'hh')`
* `k77(36, 'atedi')`
* `k77(37, '.or')`
* `k77(38, 'g","')`

![CyberChef 2](imgs/maliciousMail.png)

Concatenating them, the string **bapanivato.abjibapanichhatedi.org** is obtained, that was the domain name of `184.107.174.122`.
This is the exact same domain that Zeek's `dns.log` shows being resolved by the compromised workstation `172.16.1.126` to the IP `184.107.174.122`.

This cryptographic correlation provides definitive proof that the email `2016-07-05-1352-UTC.eml` (the FedEx phishing email addressed to Nick 
Chevotarevich) is the initial access vector that triggered the entire infection chain observed in the PCAP.

## Conclusions

The investigation confirms that the workstation `Chevotarevich-PC` (IP: `172.16.1.126`, MAC: `00:50:8b:ab:2e:3c`, user: `nick.chevotarevich`) was compromised on 2016-07-06 at 00:12:05 UTC.

The infection chain is as follows:
1. **Initial Access**: The user opened a phishing email (`2016-07-05-1352-UTC.eml`) 
   pretending to be a FedEx delivery notification, addressed to "Dear NICK". 
   The attached `FedEx_ID_00000611231.zip` contained the malicious script 
   `FedEx_ID_00000611231.doc.js`.
2. **Execution**: The script dynamically constructed the domain 
   `bapanivato.abjibapanichhatedi.org`, which resolved to `184.107.174.122`.
3. **Payload Delivery**: The workstation downloaded multiple disguised 
   executables (`.png` files actually containing `application/x-dosexec` / `text/x-php`).
4. **Secondary Payload**: A second malicious payload was fetched from `185.118.67.195`.
5. **Exfiltration**: An HTTP POST request with a Base64-encoded binary 
   payload was sent to `90.149.107.130`, indicating an exfiltration activity.





