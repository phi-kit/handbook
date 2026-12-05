# Computer (Logic Gates and Silicon Chips)

- **Era:** New World, Americas & Space Age Era
- **Purpose:** Automate the extraordinarily complex orbital mechanics calculations, rocket guidance, trajectory corrections, and telemetry required for the Moon Mission—tasks far too fast and error-prone for human calculation alone.

## Raw Materials & Prerequisites

- **Mathematician & programmer:** Ryusui's brother, **Sai Nanami**, revived in India to design the computer architecture and write the software.
- **Ultra-pure silicon (for semiconductors) or vacuum tubes/relays (for early stages):** Quartz sand ($\text{SiO}_2$) reduced with carbon and refined to electronic-grade monocrystalline silicon ingots.
- **Dopant elements:** Minute traces of boron (p-type) and phosphorus/arsenic (n-type) to control electrical conductivity.
- **Copper & gold wiring, fiberglass/resin circuit boards (PCBs), resistors, and capacitors.**
- **Photolithography / etching chemicals:** Photoresist polymers, UV light sources, photomasks, and hydrofluoric/nitric acid etches (for integrated circuits).
- **Input/output peripherals:** Mechanical keyboard switches, punch cards/magnetic storage, and a CRT display monitor.

## How It Is Made

1. **Starting from Binary Logic Gates:** Every computer reduces down to Boolean logic (`AND`, `OR`, `NOT`, `NAND`, `XOR`) operating on binary `1`s and `0`s (high and low voltages). Senku and Sai first prototype logic gates using discrete switches/transistors wired onto boards to build adders, flip-flops (memory), and a clock circuit.
2. **Purifying Silicon (Czochralski Process):** Quartz sand is smelted with carbon to yield metallurgical silicon, chemically converted into trichlorosilane gas for distillation to 99.9999999% ("nine nines") purity, melted in a crucible, and slowly pulled into a single crystal ingot using a seed crystal.
3. **Slicing Wafers & Doping:** The silicon ingot is sliced into razor-thin wafers and polished mirror-flat. Controlled heating diffuses trace boron or phosphorus atoms into specific regions, creating p-type and n-type semiconductors that form diodes and **transistors** (microscopic voltage-controlled switches).
4. **Building Integrated Circuits (ICs):** Using masks, UV light, and acid etching (photolithography), dozens to thousands of transistors and metallic interconnects are patterned onto a single silicon die—shrinking room-sized vacuum-tube logic into compact, reliable chips.
5. **Assembling the CPU & Memory:** The arithmetic logic unit (ALU), control unit, registers, and RAM/ROM chips are soldered onto printed circuit boards and synchronized by a quartz crystal oscillator clock.
6. **Programming the Guidance Software:** Sai writes assembly/machine code (and early high-level routines) to compute rocket thrust curves, Hohmann transfer orbits, fuel burn timings, and docking trajectories, turning raw hardware into a flight computer.

## Real-World Science & Notes

- **The Power of NAND:** A `NAND` gate is functionally complete—meaning you can build *any* other logic gate (`NOT`, `AND`, `OR`, `XOR`), memory latch, or full CPU using nothing but `NAND` gates.
- **Apollo-Era Realism:** You do *not* need a modern 3-nanometer smartphone processor to fly to the Moon. The real 1969 Apollo Guidance Computer (AGC) ran at just **2.048 MHz**, had **2 KB of RAM** and **36 KB of ROM**, and was built from roughly 5,600 simple 3-input NOR logic gates. That makes Senku and Sai's early-IC computer genuinely plausible for lunar navigation!
- **Why Silicon?** Silicon is abundant (second most common element in Earth's crust), forms a natural, stable electrical insulator ($\text{SiO}_2$, silicon dioxide) when heated in oxygen, and operates reliably at higher temperatures than germanium.
- **Anime/Manga Simplification:** Cleanroom photolithography requires dust-free environments where a single speck of pollen can ruin a chip, plus ultra-pure reagents and precision steppers. *Dr. Stone* smartly keeps the Moon-mission computer at a retro, large-feature-size IC / discrete-transistor scale rather than trying to jump straight to modern nanometer microprocessors.
