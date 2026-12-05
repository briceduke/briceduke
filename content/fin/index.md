---
menus: "main" # don't change
title: "fin"
date: "2026-11-29"
summary: "fin is an open-source packet analyzer written in Rust.  It takes the same flags as tshark (Wireshark's command-line tool) and returns the same answers much faster.  On a 368 MB capture with 791,615 packets, it pulls every TLS server name in 0.206 seconds, against 6.39 seconds for tshark 4.6.9.<br><br>tshark decodes every layer of every packet and then shows you the part you asked for.  fin compiles the question into one plan and reads only the bytes that plan needs.  Right now it supports three fields (the IPv4 source address, the TLS server name, and the HTTP Host header) across classic pcap and pcapng files, plus server names from QUIC Initials.<br><br>Matching tshark is the whole product, so I built the checker first.  It runs tshark and fin on the same files and compares the output line by line.  fin may print less than tshark, but it never prints a different value: anything it can't prove is dropped and counted, and the process exits nonzero.  On that capture it proves 1,251 of tshark's 1,252 server names.<br><br>Next is reassembling QUIC handshakes that span more than one packet, then an index over a directory of captures, a Parquet export, and a desktop app.<br><br>Stack highlights: Rust, pcap/pcapng, TLS, QUIC, HTTP.<br><br>[view the repo](https://github.com/briceduke/fin)"
backgroundColor: "#101010"
accentColor: "#FFFFFF"
---
