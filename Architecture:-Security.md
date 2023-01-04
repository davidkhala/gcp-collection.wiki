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
  - [Hardware root of trust](https://github.com/davidkhala/gcp-collections/blob/main/README.md#hardware-root-of-trust)
  - We developed automated systems to do the following:
    - Ensure that servers run up-to-date versions of their software stacks (including security patches).
Detect and diagnose hardware and software problems.
Ensure the integrity of the machines and peripherals with verified boot and implicit attestation.
Ensure that only machines running the intended software and firmware can access credentials that allow them to communicate on the production network.
Remove or re-allocate machines from service when they're no longer needed.
# [Service deployment](https://cloud.google.com/docs/security/infrastructure/design#secure-service)

# [Data storage](https://cloud.google.com/docs/security/infrastructure/design#secure-data)

# [Internet communication](https://cloud.google.com/docs/security/infrastructure/design#secure-internet)

# [Operations](https://cloud.google.com/docs/security/infrastructure/design#operational-security)