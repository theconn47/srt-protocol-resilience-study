# SRT Protocol Resilience Study
## Evaluating Video Transport Protocol Performance in Degraded Network Conditions

---

## Overview

This project benchmarks three common video transport protocols — **SRT**, **RTMP**, and **HLS** — under simulated degraded network conditions representative of contested RF environments, satellite links, and military MANET networks.

The core question: **which protocol is most suitable for live tactical video transport where packet loss and latency are unavoidable?**

All tests were conducted on a controlled Linux test bench using FFmpeg for encoding/streaming and Linux `tc netem` for deterministic network impairment injection.

---

## Motivation

Live video transport over degraded RF links is a fundamental challenge in tactical ISR (Intelligence, Surveillance, Reconnaissance) operations. Drone feeds, command post streaming, and sensor video must remain usable under conditions that would cripple traditional streaming infrastructure.

Standard protocols like RTMP — widely used in commercial live streaming — were designed for reliable, low-latency internet connections. They were not designed for:

- High packet loss (10–40%) common in MANET and contested RF environments
- High latency links (100–500ms RTT) common in satellite and long-range radio
- Dynamic link quality that changes as platforms move

SRT (Secure Reliable Transport) was purpose-built for exactly these conditions, using ARQ (Automatic Repeat reQuest) retransmission within a configurable latency budget, allowing it to recover lost packets without the unbounded latency growth that plagues TCP-based protocols like RTMP.

---

## Test Environment

**Hardware:** Desktop PC, Ubuntu 24.04 LTS, 24GB RAM, 64-bit processor

**Software:**
- FFmpeg 6.1.1 (with libsrt support)
- Nginx 1.24.0 + nginx-rtmp-module
- Linux tc + netem (iproute2)

**Stream Parameters:**
- Resolution: 1280x720
- Frame rate: 30fps
- Video codec: H.264 (libx264, veryfast preset)
- Video bitrate: 2000kbps target
- Audio: AAC 128kbps
- Container: FLV (RTMP), MPEG-TS (SRT), HLS segments (HLS)

**Network Impairment Tool:** `tc qdisc netem` on loopback interface

---

## Test Methodology

Each protocol was tested under four network conditions applied via `tc netem`:

| Scenario | Packet Loss | Added Latency | RF Analog |
|---|---|---|---|
| Baseline | 0% | 0ms | Clean LAN |
| Low degradation | 5% | 0ms | Mild RF interference |
| Moderate degradation | 20% | 0ms | Congested MANET |
| Severe degradation | 20% | 200ms | Satellite / long-range RF |
| Extreme degradation | 40% | 200ms | Contested / jamming environment |

Impairment was applied with:
```bash
sudo tc qdisc add dev lo root netem loss X% delay Yms
```

Each test ran for a minimum of 3 minutes. Key metrics captured:
- Frames per second (fps)
- Encoding speed relative to real time (speed)
- Bitrate stability
- Stream failure or error events

---

## Results

### Summary Table

| Condition | RTMP fps | RTMP speed | SRT fps | SRT speed | RTMP outcome |
|---|---|---|---|---|---|
| 5% loss, 0ms delay | 30 | 1x | 30 | 1x | Stable |
| 20% loss, 0ms delay | 30 | 1x | 30 | 1x | Stable |
| 20% loss, 200ms delay | 20 | 0.672x | 30 | 1x | Degraded |
| 40% loss, 200ms delay | 2.5 | 0.086x | 30 | 1x | Fatal collapse |

### Key Findings

**Finding 1: RTMP and SRT perform identically under packet loss alone**

At 5% and 20% packet loss with no added latency, both protocols maintained 30fps and 1x real-time speed. RTMP's underlying TCP retransmission handled losses transparently. This mirrors clean MANET conditions where nodes are close and RTT is low.

**Finding 2: Latency exposes TCP's fundamental weakness**

Adding 200ms delay alongside 20% loss caused RTMP to drop to 20fps at 0.672x real-time speed. TCP's retransmission strategy requires waiting for acknowledgements across the full round trip before retransmitting — under a 200ms RTT this creates compounding backlog. SRT maintained 30fps at 1x throughout the same test.

**Finding 3: RTMP catastrophically fails under extreme conditions**

At 40% loss + 200ms delay, RTMP degraded from 30fps to 2.5fps within 28 seconds before suffering a fatal error cascade and exiting. A live tactical feed running at 0.086x real-time speed would be showing footage from over 10 minutes ago — operationally useless for ISR.

**Finding 4: SRT maintains real-time delivery where RTMP collapses**

Under identical 40% loss + 200ms conditions, SRT ran for the full 3-minute test duration at 30fps and exactly 1x real-time speed. SRT explicitly drops packets that cannot be retransmitted within its latency budget rather than waiting indefinitely — preserving real-time delivery at the cost of occasional frame corruption. For tactical video this is the correct tradeoff.

---

## Why This Matters for Tactical Video

The fundamental difference between RTMP and SRT under degraded conditions comes down to their retransmission philosophy:

**RTMP/TCP:** Guarantees delivery of every packet, at the cost of unbounded latency growth. Under high loss + high latency links, TCP's congestion window collapses and the stream falls catastrophically behind real time.

**SRT:** Retransmits lost packets only within a configurable latency budget. Packets that cannot be recovered in time are dropped. The stream stays anchored to real time. Downstream decoders see occasional corruption but always see current footage.

For ISR drone feeds, command post video, and sensor streaming over contested RF networks, a stream that is current but occasionally glitchy is operationally superior to one that is perfect but minutes behind reality.

---

## Reproducing This Study

### Prerequisites
```bash
sudo apt install -y ffmpeg nginx libnginx-mod-rtmp iproute2 net-tools iperf3
```

### Verify SRT support
```bash
ffmpeg -protocols 2>&1 | grep srt
```

### Apply network impairment
```bash
sudo tc qdisc add dev lo root netem loss 40% delay 200ms
```

### Remove impairment
```bash
sudo tc qdisc del dev lo root
```

### RTMP test stream
```bash
ffmpeg -re -f lavfi -i testsrc=size=1280x720:rate=30 -f lavfi -i sine=frequency=1000 \
-c:v libx264 -preset veryfast -b:v 2000k -c:a aac -b:a 128k \
-f flv rtmp://localhost/live/test
```

### SRT test — listener
```bash
ffmpeg -re -f lavfi -i testsrc=size=1280x720:rate=30 -f lavfi -i sine=frequency=1000 \
-c:v libx264 -preset veryfast -b:v 2000k -c:a aac -b:a 128k \
-f mpegts srt://127.0.0.1:9000?mode=listener
```

### SRT test — caller
```bash
ffmpeg -i srt://127.0.0.1:9000?mode=caller -c copy -f null -
```

---

## Author

Conor Yarbrough — Broadcast & Streaming Engineer  
Specializing in live encoding, signal engineering, and cloud media infrastructure.  
Exploring applications of resilient video transport in tactical and defense technology contexts.

GitHub: [theconn47](https://github.com/theconn47)
