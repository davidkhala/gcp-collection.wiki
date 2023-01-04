# [Low-level infrastructure](https://cloud.google.com/docs/security/infrastructure/design#secure-low-level)
- the physical premises of our data centers
  - For Google owned data centers, [Data center Security](https://www.google.com/about/datacenters/data-security/): We use biometric identification, metal detection, cameras, vehicle barriers, and laser-based intrusion detection systems.
  - For third-party data centers, there are Google-controlled physical security measures on top of the security layers of the data center operator
    - we operate independent biometric identification systems, cameras, and **metal detectors** 
- the hardware in our data centers
  - We design the server boards and the networking equipment.
  - We design custom chips, including hardware security chip [Titan](https://cloud.google.com/blog/products/identity-security/titan-in-depth-security-in-plaintext)
- the software stack running on the hardware.
  - We use cryptographic signatures for low-level components like the baseboard management controller (BMC), BIOS, bootloader, kernel, and base OS image. These signatures can be validated during each boot|update cycle
  - **hardware root of trust**
    - The first integrity check for Google servers uses a hardware root of trust.
    - Each server in the data center has its own unique identity. This identity can be tied to the hardware root of trust and the software with which the machine boots
# [Service deployment](https://cloud.google.com/docs/security/infrastructure/design#secure-service)

# [Data storage](https://cloud.google.com/docs/security/infrastructure/design#secure-data)

# [Internet communication](https://cloud.google.com/docs/security/infrastructure/design#secure-internet)

# [Operations](https://cloud.google.com/docs/security/infrastructure/design#operational-security)