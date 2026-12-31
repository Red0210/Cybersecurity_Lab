# Concise EMAIL ROULETTE Report

The investigation of the network traffic captured on July 6, 2016 (from the *EMAIL ROULETTE* exercise) and the six provided suspicious emails provides strong evidence of a Windows workstation compromise triggered by a malicious phishing email attachment.

The observed network activity is consistent with a multi-stage infection in which an obfuscated JavaScript downloader (`FedEx_ID_00000611231.doc.js`), distributed inside a `.zip` archive attached to a spoofed FedEx notification, resolved and contacted a remote distribution server to retrieve multiple disguised executables.

Subsequent network activity indicates a secondary payload download, a possible Miuref/Boaxxe check-in, and an outbound HTTP `POST` request carrying an encoded binary payload consistent with data exfiltration.

## Affected workstation

| Parameter | Value |
|---|---|
| IP address | `172.16.1.126` |
| MAC address | `00:50:8b:ab:2e:3c` |
| Hostname | `Chevotarevich-PC` |
| Domain | `saigonroulettesolutions.com` |
| Associated user account | `nick.chevotarevich` (`nick.chevotarevich@saigonroulettesolutions.com`) |

The workstation and associated user account were identified by correlating Zeek DHCP logs (`dhcp.log`) with the recipient information in the phishing emails.

## Incident reconstruction

| Event | Inferred ATT&CK Tactic |
|---|---|
| Delivery of phishing email (`2016-07-05-1352-UTC.eml`) masquerading as a FedEx notification (`NICK, Problems with item delivery, n.00000611231`) with attachment `FedEx_ID_00000611231.zip` containing `FedEx_ID_00000611231.doc.js`. | Initial Access |
| Suspected user interaction and execution of the obfuscated JavaScript downloader (`FedEx_ID_00000611231.doc.js`). | Execution |
| DNS resolution of `bapanivato.abjibapanichhatedi.org` to `184.107.174.122`, matching the domain reconstructed from fragments `30–38` of the malicious script. | Command and Control |
| Five HTTP `GET /counter/` requests (`rnd=01` to `rnd=05`) sent to `184.107.174.122:80`, delivering disguised `.png` files identified by Zeek as Windows executables (`application/x-dosexec`) and one PHP script (`text/x-php`). | Command and Control |
| HTTP check-in and retrieval of a secondary payload (`2,061,391` bytes) from `185.118.67.195:80`. | Command and Control |
| Suspicious HTTP `POST` request (432-byte Base64-encoded binary body, fake `Mozilla/4.0` User-Agent, 0-byte response) sent to `90.149.107.130:80`. | Exfiltration |

## Infection-related infrastructure

| Endpoint | Protocol | Inferred Role | Assessment |
|---|---|---|---|
| `184.107.174.122:80` (`bapanivato.abjibapanichhatedi.org`) | HTTP | Initial payload delivery (Nemucod) | Hosts the `/counter/` endpoint serving Windows executables (`application/x-dosexec`) and a `text/x-php` file disguised with `.png` extensions. |
| `185.118.67.195:80` | HTTP | C2 check-in / Secondary payload delivery | Associated with the `Miuref/Boaxxe Checkin` Suricata alert and the transfer of a 2,061,391-byte resource. |
| `90.149.107.130:80` | HTTP | Exfiltration endpoint | Receives a 432-byte `POST` request containing an obfuscated/encrypted Base64-encoded binary payload using a spoofed `Mozilla/4.0` User-Agent. |

## Indicators of Compromise (IoCs)

**Malicious email indicators:**

* **Email file:** `2016-07-05-1352-UTC.eml`
* **Sender:** `FedEx 2Day A.M. <vincent.hawkins@ukmarqueewarehouse.co.uk>`
* **Subject:** `NICK, Problems with item delivery, n.00000611231`
* **Attachment / Inner script:** `FedEx_ID_00000611231.zip` → `FedEx_ID_00000611231.doc.js`

**Suspicious domain:**

* `bapanivato.abjibapanichhatedi.org`

**Infection-related network endpoints:**

* `184.107.174.122:80`
* `185.118.67.195:80`
* `90.149.107.130:80`

**Key network patterns:**

* `GET /counter/?ad=...&id=...&rnd=01` through `rnd=05` toward `184.107.174.122:80`
* `POST` request (432-byte body, `User-Agent: Mozilla/4.0`) toward `90.149.107.130:80`

## Considerations, limitations and conclusions

The collected network and email evidence lead to the conclusion that workstation `Chevotarevich-PC` (`172.16.1.126`) was compromised by the FedEx phishing email (`2016-07-05-1352-UTC.eml`), as proven by the exact match between the domain reconstructed from the obfuscated `.js` attachment (`bapanivato.abjibapanichhatedi.org`) and the DNS/HTTP logs in the PCAP.

It was not possible to extract the exact plaintext content of the 432-byte `POST` request sent to `90.149.107.130:80`, as the Base64-decoded payload remains an unreadable binary blob (likely compressed or encrypted).

It was possible to analyze the attack because the malicious HTTP exchanges occurred unencrypted, allowing the usage of Suricata, Zeek and Tshark.
Additionally, inspection of the email attachments using CyberChef made it possible to safely analyze the JavaScript fragments.


