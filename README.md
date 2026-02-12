# IT Support Practical Task – System Check & Troubleshooting

## 📌 Overview
This task demonstrates basic IT Support skills, including:
- System information retrieval
- Network configuration verification
- Internet connectivity testing
- Simulated troubleshooting scenario
- Documentation of the resolution process

This task was completed as part of **Course 1: Technical Support Fundamentals**.

## System Information

**Operating System:** Windows 10 / 11  
**System Type:** 64-bit Operating System  
**Processor:** (Insert your processor name)  
**Installed RAM:** (Insert RAM size)  

### Command Used:
windows + R
msinfo32

## Network Status Verification

To verify network configuration, the following commands were executed through the command prompt:
ipconfig
ping google.com

### Findings:
- IPv4 Address: (Insert IPv4 address)
- Subnet Mask: (Insert subnet mask)
- Default Gateway: (Insert gateway)
- Internet Status: Connected

## Simulated Issue – Internet Disconnection

### Scenario:
Wi-Fi adapter was manually disabled to simulate a network failure.

### Command Executed:
ping google.com

### Error Observed:
Ping request could not find host google.com.
Please check the name and try again.

### Root Cause:
- No active network connection
- DNS server unreachable
- Network adapter disconnected


## Troubleshooting & Resolution

### Steps Taken:

1. Re-enabled Wi-Fi adapter.
2. Renewed IP configuration using:
ipconfig /release
ipconfig /renew

3. Tested internet connectivity again:
ping google.com

### Result:
- Successful DNS resolution
- Internet connectivity restored
- Ping replies received successfully

## Conclusion

This task demonstrates the steps I took to troubleshoot a network issue by:

- Understanding the system specifications
- Basic networking concepts (IP address, DNS, gateway)
- Use of command-line tools
- Structured troubleshooting methodology
- Problem identification and resolution
- Professional documentation practices

## Tools Used
- Windows Command Prompt
- System Information Utility (msinfo32)
- GitHub for documentation

## Author
Jabulile Ngomane  
Aspiring IT Support Specialist 



