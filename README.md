# How the Web Works

An interactive, single-page lesson that shows students what really happens in the 0.2 seconds after they press Enter, from typing a URL to the page appearing. It covers HTTP, the OSI and TCP/IP models, encapsulation, network devices and troubleshooting. Written for Grade 12 / first-year university students.

## What's inside

| Part | What students do |
| --- | --- |
| Watch it | Play an animated sequence diagram of a real page load (DNS, TCP handshake, HTTP request and response), with a browser preview, a packet inspector (fields, layers, real bytes) and a Wireshark-style packet capture. Three stories: normal visit, 404 Not Found, and a password stolen over plain HTTP until HTTPS fixes it. |
| Why layers | Five reasons networks use layered models. |
| OSI & TCP/IP | Clickable side-by-side map of both models, with an app picker (web, email, video call, game…) and a key-differences table. |
| Encapsulation | Watch data travel down the sender's layers and up the receiver's, as headers are added and removed. Click any header to see what's inside it. |
| Devices | Send a packet through laptop → access point → switch → router → modem → firewall → server and see how deeply each device looks. |
| DevTools | A browser developer-tools panel with headers, response body and timing. |
| Status codes | 17 HTTP status codes with real-life examples, methods, and the history of HTTP versions. |
| Protocols | Searchable protocol finder (with ports and OSI layers) and a TCP vs UDP race. |
| Fix it | Troubleshooting mystery game: run real commands from the bottom layer up and find the hidden fault. |
| Myths | Flip cards that bust common misconceptions. |
| Try it | Real commands (`curl -v`, `nslookup`, `tracert`) with sample output. |
| Practice | OSI stack-building game, flashcards and a 22-question quiz. |

## How to use

No build step and no server code. Open `index.html` in any modern browser, or use the GitHub Pages link for this repository.

Progress, the best game time and the quiz score are saved only in each student's own browser (`localStorage`).

## Notes

- IP addresses such as 203.0.113.10 are reserved for documentation and teaching.
- Times and command outputs are typical sample values, not live measurements.
- Model, device, protocol and troubleshooting content is adapted from the Networking Models Interactive Lab.

Free to use and adapt for classroom teaching.
