Simple ARP Spoof Detector

A lightweight Python network security tool that detects potential ARP spoofing attacks in real-time using packet sniffing.
🚨 What is ARP Spoofing and Why Should You Care?

ARP Spoofing (or ARP Poisoning) is a cyber attack where a malicious actor sends falsified ARP (Address Resolution Protocol) messages over a local network. This links the attacker's MAC address with the IP address of a legitimate computer or server on the network, effectively allowing them to:

    Intercept network traffic (man-in-the-middle attacks)

    Steal sensitive data like passwords and financial information

    Disrupt network connectivity for specific devices

    Launch further attacks like session hijacking

🎯 Practical Scenario Where This Tool Shines

Imagine you're working in a coffee shop using their WiFi. Suddenly, your internet connection becomes unstable, or you notice unusual network activity. An attacker on the same network could be using ARP spoofing to:

    Redirect your traffic through their device

    Capture your login credentials to social media, email, or banking sites

    Modify your communications without your knowledge

This detector would immediately alert you when such suspicious ARP activity occurs, giving you a chance to disconnect and protect your data.
🔧 Installation
bash

# Clone the repository
git clone https://github.com/yourusername/simple-arp-spoof-detector.git

# Install required dependencies
pip install scapy

🚀 Usage
bash

# Run the detector (requires administrator privileges)
sudo python arp_detector.py

🔍 Deep Code Explanation
For Beginners: Understanding the Basics

If you're new to networking or Python, here's a detailed breakdown:
1. Import and Initial Setup
python

from scapy.all import sniff 
IP_MAC_Map = {}

    scapy: A powerful Python library for network packet manipulation

    sniff: A function that captures network packets

    IP_MAC_Map: An empty dictionary to store IP-to-MAC address mappings

2. The Core Detection Function
python

def processPacket(packet):
    src_IP = packet['ARP'].psrc
    src_MAC = packet['Ether'].src

Breaking it down:

    packet: A captured network packet

    src_IP: Extracts the source IP address from the ARP layer

    src_MAC: Extracts the source MAC address from the Ethernet layer

Think of it like this:

    IP Address = Your home address (can change)

    MAC Address = Your social security number (unique to your device)

3. The Detection Logic
python

if src_MAC in IP_MAC_Map.keys():
    if IP_MAC_Map[src_MAC] != src_IP:
        try:
            old_IP = IP_MAC_Map[src_MAC]
        except: 
            old_IP = "unknown"
        message = ("\n Possible ARP attack detected \n "
                    + "Involving machine with IP address \n " 
                    + str(old_IP) + " and " + str(src_IP)
                     +"\n ")
        return message
else: 
    IP_MAC_Map[src_MAC] = src_IP

How the detection works:

    Check if we've seen this MAC before: if src_MAC in IP_MAC_Map.keys()

    Compare current IP with stored IP: if IP_MAC_Map[src_MAC] != src_IP

    If they don't match - ALERT! This means the same physical device is claiming to have multiple IP addresses

Real-world analogy:
Imagine someone with the same fingerprint (MAC) claiming to be both "John" (IP1) and "Mike" (IP2) at different times. This is suspicious behavior!
4. The Packet Sniffer
python

sniff(count=0, filter="arp", store=0, prn=processPacket)

Parameters explained:

    count=0: Capture packets indefinitely (never stop)

    filter="arp": Only capture ARP packets (ignores other traffic)

    store=0: Don't store packets in memory (better performance)

    prn=processPacket: Call our detection function for each packet

🛡️ How It Protects You

This tool acts as a network watchdog that:

    Monitors all ARP traffic on your network

    Learns normal device behavior (which IP belongs to which MAC)

    Instantly alerts you when suspicious activity is detected

    Requires no network configuration - just run it!

⚠️ Important Notes

    Requires administrator/root privileges to capture packets

    Should be used on trusted networks only

    May generate false positives in dynamic DHCP environments

    For production use, consider additional verification methods

🎓 Learning Value

This project is excellent for learning about:

    Network security fundamentals

    Packet analysis with Python

    ARP protocol mechanics

    Real-time monitoring systems

    Dictionary operations in Python
