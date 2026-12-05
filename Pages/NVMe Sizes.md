# NVMe Sizes

NVMe SSDs are described by two different kinds of "size": their **physical form factor** (how long/wide the stick is) and their **storage capacity** (how much data it holds).

---

## 1. M.2 Physical Sizes (Form Factors)

Most consumer NVMe drives use the **M.2** form factor. The 4- or 5-digit number tells you its exact dimensions in millimeters:

- **First 2 digits** = Width in millimeters (almost always **22mm** for SSDs)
- **Remaining digits** = Length in millimeters (e.g., **80mm** or **110mm**)

For example, **M.2 2280** means **22mm wide × 80mm long**.

| M.2 Size | Dimensions (W × L) | Common Devices & Use Cases |
| --- | :---: | --- |
| **2230** | 22mm × 30mm | Handheld gaming PCs (Steam Deck, ASUS ROG Ally, MSI Claw), Microsoft Surface devices, ultra-compact laptops |
| **2242** | 22mm × 42mm | Compact laptops (Lenovo ThinkPads, Legion Go), mini PCs, secondary laptop slots |
| **2260** | 22mm × 60mm | Uncommon; occasionally found in older or niche laptops |
| **2280** | 22mm × 80mm | **Universal standard** for desktops, most laptops, external enclosures, and PlayStation 5 |
| **22110** | 22mm × 110mm | Enterprise servers, workstations, and select high-end desktop motherboards (extra length allows power-loss protection capacitors) |

### Thickness: Single-Sided vs. Double-Sided
- **Single-Sided (NAND chips on top only, ~2.2mm thick):** Fits virtually all thin laptops, handhelds, and tight enclosures.
- **Double-Sided (NAND chips on both sides, ~3.5mm thick):** Common on high-capacity drives (4TB–8TB). Fits desktops and PS5 easily, but may not physically clear the motherboard in ultra-thin laptops.
- **Heatsinks:** Pre-installed heatsinks are great for desktops and PS5 (must stay under PS5's 11.25mm total height limit), but will **not** fit inside laptops or handhelds.

### M.2 Connector Keying (NVMe vs. SATA)
- **M-Key** (one notch on the right): Standard for **PCIe NVMe** drives (x4 lanes).
- **B+M Key** (two notches): Usually **M.2 SATA** (much slower, capped at ~550 MB/s) or older PCIe x2 NVMe drives. Always verify the drive says **NVMe / PCIe** rather than SATA.

---

## 2. Other NVMe Form Factors (Enterprise & Workstation)

| Form Factor | Shape | Typical Use |
| --- | --- | --- |
| **U.2 / U.3** | 2.5-inch drive (7mm–15mm thick) | Servers and workstations; hot-swappable with high capacity and thermal headroom |
| **PCIe AIC (Add-In Card)** | Full-size PCIe expansion card | Desktops/workstations needing massive cooling or RAID arrays directly in a PCIe slot |
| **EDSFF (E1.S / E3.S)** | Ruler-style enterprise modules | Modern data centers replacing U.2/M.2 for density and airflow |

---

## 3. Common Storage Capacities

| Advertised Capacity | Usable Space in Windows (~GiB) | Typical Use Case |
| --- | :---: | --- |
| **500 GB** | ~465 GB | OS + apps + 2–4 modern AAA games |
| **1 TB** | ~931 GB | Good baseline for OS + moderate game library |
| **2 TB** | ~1.86 TB | Sweet spot for modern gaming PCs (many AAA games are 100–150 GB each) |
| **4 TB** | ~3.72 TB | Heavy gaming libraries, 4K video editing, large AI/media collections |
| **8 TB** | ~7.45 TB | Maximum mainstream M.2 2280 capacity; workstation / archive / no-compromise builds |

> **Tip on Keeping Space Free:** Try to leave **10–15% free space** on any NVMe SSD so the controller has room for wear leveling and SLC caching—filling an SSD completely can noticeably slow down write speeds.
