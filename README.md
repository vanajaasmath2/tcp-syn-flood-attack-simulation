TCP SYN Flood Attack Simulation and Network Performance Analysis

1. Project Overview

This project demonstrates a TCP SYN Flood attack simulation in a controlled virtual lab environment using Kali Linux.

The objective was to understand how excessive TCP SYN traffic can affect a target system's resource utilization and network performance.

2. Objectives

- Understand the TCP three-way handshake.
- Learn how a SYN Flood attack works.
- Simulate suspicious TCP SYN traffic in an authorized lab.
- Observe CPU utilization during the test.
- Understand the impact of excessive network traffic.
- Learn basic DoS attack detection concepts.

3. Lab Environment

Component| Details
Attacking machine| Kali Linux
Target machine| Windows
Virtualization| VMware Workstation
Tool| hping3
Monitoring tool| Windows Task Manager
Target IP| 192.168.188.128

4. Project Methodology

1. Set up the virtual lab environment.
2. Identified the target machine's IP address.
3. Used Kali Linux for network traffic simulation.
4. Used hping3 to generate TCP SYN traffic.
5. Monitored system resource utilization using Windows Task Manager.
6. Observed CPU utilization during the captured test.

5. Observations

- TCP SYN traffic was generated from the Kali Linux environment.
- The target system's CPU utilization was approximately 80% in the captured screenshot.
- The experiment demonstrated how excessive network traffic can affect system resources.

Note: The screenshot records CPU utilization during the test; it does not independently establish that all CPU usage was caused by the test.

6. Security Concepts Learned

- TCP three-way handshake.
- Denial-of-Service (DoS) attacks.
- TCP SYN Flood attacks.
- Network traffic analysis.
- System resource monitoring.
- Basic network security concepts.

7. Prevention and Mitigation

- Enable SYN Flood protection.
- Configure firewall rules.
- Monitor unusual network traffic.
- Use network intrusion detection systems.
- Apply rate limiting where appropriate.
- Monitor system performance and suspicious connection patterns.

8. Conclusion

This project helped me understand TCP SYN Flood attacks, network traffic generation, and system resource monitoring. It also improved my understanding of DoS attack behavior and basic network defense techniques.

9. Tools Used

- Kali Linux
- hping3
- VMware Workstation
- Windows Task Manager

Disclaimer: This experiment was intended for educational purposes in an authorized virtual lab environment. Do not perform DoS testing against public or unauthorized systems.
