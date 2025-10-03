# Custom Desktop PC Build – Group 6

**Course**: CSARCH2  
**Section**: S20  
**Group Members**:  
- Johann Casio
- Ethan Lim
- Andre Llanes
- Noreen Mabeza
- Erik Rodriguez  

---

## 1. Introduction
  This project focuses on designing a custom desktop PC build intended for general-purpose use and light productivity tasks such as programming, multimedia consumption, and web browsing. To balance cost and performance, the build uses current-generation components while avoiding obsolete parts. Since the chosen CPU (Ryzen 7 5700G) comes with integrated graphics, the system can handle everyday workloads and casual gaming without the need for a dedicated GPU, making it both practical and budget-friendly.

  The build was created under a ₱20,000 budget constraint, sourcing parts from local Metro Manila suppliers to reflect realistic pricing and availability. Considerations were made for component compatibility, upgrade potential, and value for money, ensuring that each part works seamlessly with the others while leaving room for future improvements.

---

## 2. Draft Build (PCPartPicker)
This build uses **PCPartPicker System Builder** for compatibility check. 
PCPartPicker Permalink: https://pcpartpicker.com/list/RvMpC8

### Summary Table 
| Component       | Model                                                  | Price (USD)     | Notes                                        |
|-----------------|--------------------------------------------------------|-----------------|----------------------------------------------|
| CPU             | AMD Ryzen 7 5700G                                      | $163.99         | Integrated GPU, 8 cores, comes with cooler   |
| CPU Cooler      | Stock Wraith Stealth                                   | ...             | Included with CPU                            |
| Motherboard     | Asus Prime A520M-K (AM4)                               | $160.90         | AM4 socket, supports DDR4                    |
| RAM             | Teamgroup T-Force Vulcan Z 16GB (2x8GB) DDR4-3600MHz   | $37.99          | DDR4-3200 speed, CL16 latency                |
| Storage 1       | Kingston NV3 500GB NVMe PCIe 4.0 SSD                   | $40.99          | 500GB NVMe SSD                               |
| Graphics Card   | Integrated Radeon Vega 8 Graphics                      | ...             | Included in Ryzen 7 5700G                    |
| Power Supply    | MSI MAG A500DN 500watts 80+ Power Supply               | $92.69          | 500W 80+ Standard PSU                        |
| Case            | Darkflash DB330M mATX                                  | $64.98          | MicroATX tower with tempered glass side panel|
| Case Fans       | Thermalright TL-S12*3 120mm ARGB                       | $15.59          | 120mm PWM fans with ARGB lighting            |
| **Total**       |                                                        | **$581.13**     |                                              |

---

## 3. Local Manila Build
This build uses **locally available parts** from Manila vendors.
Google spreadsheet link: https://docs.google.com/spreadsheets/d/1iIFGiA8TXMvoQ5YF-vg2967sA6GriAmEBm-KQniyLL8/edit?usp=sharing 

### Local Build Table
| Component       | Model                                                  | Vendor & Link                                                                                                                                                                       | Price (Php)    | Compatibility Notes                                                             |
|-----------------|--------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------|---------------------------------------------------------------------------------|
| CPU             | AMD Ryzen 7 5700G                                      | [DynaQuest PC](https://dynaquestpc.com/products/amd-ryzen-7-5700g-3-8-4-6ghz-8-core-processor-tray-type-with-heatsink-fan?variant=46692516167973)                                   | ₱7,750.00      | AM4 socket CPU, compatible with A520 motherboard                                |
| CPU Cooler      | Stock Wraith Stealth                                   | [DynaQuest PC](https://dynaquestpc.com/products/amd-ryzen-7-5700g-3-8-4-6ghz-8-core-processor-tray-type-with-heatsink-fan?variant=46692516167973)                                   | ...            | Comes with CPU, fits case clearance                                             |
| Motherboard     | Asus Prime A520M-K (AM4)                               | [DynaQuest PC](https://dynaquestpc.com/products/asus-prime-a520m-k-csm-am4-motherboard?variant=46604365725989)                                                                      | ₱3,160.00      | AM4 socket supports Ryzen 5000 CPUs, DDR4 RAM slots                             |
| RAM             | Teamgroup T-Force Vulcan Z 16GB (2x8GB) DDR4-3600MHz   | [DynaQuest PC](https://dynaquestpc.com/products/teamgroup-t-force-vulcan-z-16gb-2x8gb-ddr4-3600mhz-cl18-22-22-42-grey-desktop-memory-tlzgd416g3600hc18cdc01?variant=50653462757669) | ₱2,420.00      | DDR4 supported by A520 board, runs dual-channel                                 |
| Storage 1 (SSD) | Kingston NV3 500GB NVMe PCIe 4.0 SSD                   | [DynaQuest PC](https://dynaquestpc.com/products/kingston-nv3-m-2-500gb-nvme-pcie-4-0-ssd-snv3s-500g?variant=49984092799269)                                                         | ₱2,275.00      | M.2 NVMe slot available on motherboard                                          |
| GPU             | Integrated Radeon Vega 8 Graphics                      | [DynaQuest PC](https://dynaquestpc.com/products/amd-ryzen-7-5700g-3-8-4-6ghz-8-core-processor-tray-type-with-heatsink-fan?variant=46692516167973)                                   | ...            | Built into Ryzen 7 5700G, no PCIe power required                                |
| PSU             | MSI MAG A500DN 500watts 80+ Power Supply               | [DynaQuest PC](https://dynaquestpc.com/collections/components-power-supply-500-650-watts/products/msi-mag-a500dn-500watts-80-white-psu)                                             | ₱2,295.00      | 500W output, includes 24-pin, CPU 8-pin, and PCIe connectors for compatibility  |
| Case            | Darkflash DB330M mATX                                  | [DynaQuest PC](https://dynaquestpc.com/products/darkflash-db330m-matx-pc-case?variant=50467132440869)                                                                               | ₱1,590.00      | Fits MicroATX board and supports GPU length up to 305mm                         |
| Case Fans       | Thermalright TL-S12*3 120mm ARGB                       | [DynaQuest PC](https://dynaquestpc.com/products/thermalright-tl-s12-3-3-pack-black-argb-fan)                                                                                        | ₱995.00        | 120mm ARGB fans fit case mounting slots                                         |
| **Total**       |                                                        |                                                                                                                                                                                     | **₱20,485.00** |  Within budget                                                                  |

---

## 4. Compatibility Justification
- **CPU + Motherboard**: The AMD Ryzen 7 5700G uses the AM4 socket, which is fully supported by the ASUS Prime A520M-K motherboard. The board’s chipset is compatible with Ryzen 5000 series processors.
- **CPU Cooler**: The stock Wraith Stealth cooler comes bundled with the Ryzen 7 5700G and fits the AM4 socket. The case clearance also supports its size, so no aftermarket cooler is required.
- **Motherboard + RAM**: The ASUS A520M-K motherboard supports DDR4 memory, and the TeamGroup Vulcan Z kit (2×8GB DDR4-3600) is within supported speeds. Dual-channel operation is also supported for better performance.
- **Storage (SSD)**: The Kingston NV3 500GB NVMe SSD uses an M.2 PCIe 4.0 x4 interface, which is supported by the motherboard’s M.2 slot. This ensures full compatibility and fast storage performance.
- **GPU**: The Ryzen 7 5700G includes integrated Radeon Vega 8 graphics, eliminating the need for a discrete GPU. The motherboard provides video output ports, so no extra PCIe power connectors are needed.
- **PSU**: The MSI MAG A500DN is a 500W 80+ certified PSU, which is sufficient for this build since the system relies on integrated graphics. It provides all the necessary 24-pin, 8-pin CPU, and PCIe connectors for future upgrades.
- **Case**: The Darkflash DB330M supports MicroATX motherboards, making it compatible with the ASUS A520M-K. It also supports GPUs up to 305mm in length, leaving room for potential future discrete GPU upgrades.
- **Case Fans**: The Thermalright TL-S12 ARGB fans are 120mm in size, which fits the mounting slots available in the Darkflash DB330M. Their 4-pin PWM connectors allow for proper fan speed control via the motherboard.

Additional Notes from PCPartPicker
- The ASUS Prime A520M-K requires BIOS version 1401 or newer to support the Ryzen 7 5700G. If shipped with an older BIOS, an update will be necessary.
- Fan compatibility is not automatically checked by PCPartPicker, but the selected case supports 120mm fans, so manual verification was done.

---

## 5. Budget Analysis
- **Budget Limit**: ₱20,000 (+/-5%)
- **Final Total**: ₱20,485 
- ✅ Within Budget

Notes on trade-offs:
- Chose Ryzen 7 5700G with integrated graphics, removing the need for a dedicated GPU and lowering overall cost.
- Opted for a 500GB NVMe SSD instead of adding a secondary HDD/SSD to stay within budget.
- Used the stock Wraith Stealth cooler, avoiding the additional expense of an aftermarket cooler.

---

## 6. Conclusion & Learnings
In building this PC, we quickly realized how much pricing can vary between international sources and local vendors. For example, the international estimate from PCPartPicker was around $581.13 (₱34,000+), while the equivalent parts sourced from Manila vendors were priced lower and the total was around ₱20,000. This big price gap showed us how availability, import costs, and local supply can heavily affect the overall budget.

Another challenge was trying to balance compatibility with affordability. While PCPartPicker was very helpful in checking if the parts worked together, not all parts listed there are available locally. This meant we had to search through local suppliers like Dynamax and compare specifications carefully to ensure compatibility. We also had to avoid relying too much on automated tools and instead took time to understand the hardware itself, like socket types, clearance issues, and wattage requirements, so we could confidently say the build would work in real life.

Overall, our group learned that PC building is not just about picking the cheapest parts, but about making balanced decisions across performance, compatibility, and cost. We also gained a deeper appreciation of how each component contributes to the system as a whole and how important it is to double check technical details like BIOS versions, RAM standards, and case dimensions. This experience gave us both practical knowledge about hardware and problem solving skills in system design.

---
## 7. Video pitch
https://youtu.be/As29yU8N0eY

## 8. References
- Vendor links (DynaQuest)  

- https://pcpartpicker.com/list/RvMpC8  

