# Matia's Lab Notebook
# ECE 445: weekly notes- Fall 2026

**Dec 11, 2026 · Matia**

## September

**Week of Aug 31.** Ordered a Seeed XIAO ESP32-S3 to start prototyping the controller (shipped Sep 5). Next thing to settle was how wide to scope the electrical work for the RFA.

**Week of Sep 7.** STM32 CAD assignment, schematic and layout practice in KiCad. Compared two directions: a custom sensored BLDC weapon ESC (DRV8323 pre-driver, six N-FETs, Hall commutation) against an ESP32-S3 camera + ToF telemetry board. Went with camera + ToF and a commercial ESC on the weapon. RFA approved Sep 9. Next: power architecture for the proposal.

**Week of Sep 14.** Soldering assignment, plus the electrical half of the proposal (due Sep 18): power tree, safety cutoff, link budget. Two things changed from the RFA. The 3.3 V LDOs became a buck converter, since an LDO dropping 7.4 V at 800 mA would burn about 3.3 W. The camera's 2.8 V and 1.5 V rails got linear post-regulators so switcher ripple stays out of them. I also spec'd a 74HC123 retriggerable watchdog fed by a 10 Hz heartbeat, so the motor cutoff doesn't lean on firmware. Worst case lands around 427 ms against the 500 ms limit. Pack sag at 25 A peak looked like 0.63 V, still above the buck's floor, and both the video link and the I2C bus had plenty of headroom. Next: start the schematic.

## October

**Week of Oct 5.** Bought bench hardware before committing to a PCB: a Freenove ESP32-S3 (shipped Oct 8), two N20 1000 rpm gearmotors with encoders (ordered Oct 9, arrived Oct 11), and VL53L0X breakouts (shipped Oct 11).

**Week of Oct 12.** Camera comparison: GC0308, OV2640, OV5640, OV7251, judged on DVP compatibility, on-chip JPEG, and motion blur against a fast-spinning weapon. Mapped where parts come from too: E-Shop SMD stock, the purchasing app, the supply center. Started the motor control circuit off my PCB design guideline: high-side P-FET cutoff on the motor rail, then the H-bridges. Checked the N20 lead clearance at the board edge against the CAD model (2.8 mm). Six more VL53L0X arrived Oct 14.

**Week of Oct 19.** L298 from the lab drawer against the DRV8874, and screened the other drawer chips (LMD18245, PBL3717A, MC3479, a few more). Confirmed the drive H-bridge has to be on our own PCB per the competition rule; the weapon can stay a commercial ESC. Full design review on the 8-sheet KiCad schematic Oct 20: master shutdown requirement, motor-rail TVS, trace sizing for the ESC and motor current on 1 oz and 2 oz copper, buck input cap placement.

Settled 2× DRV8874 in PH/EN mode with cycle-by-cycle limiting around 2 A (3.6 kΩ on IPROPI). The L298 loses 2 to 3 V and wants a 5 V rail plus 8 diodes, so it's breadboard only. Kept the SMBJ15A TVS, 15 V standoff clearing the 13.05 V full pack, moved right at the motor rail after the cutoff FET. C302 (100 nF, 25 V) sits at U302's IN and GND pins with C303 (10 µF) behind it.

## November and December

**Week of Nov 2.** Rebuilt the motor-rail cutoff on a breadboard for the demo: 2SJ652 (Q201), SS8050 gate driver, zener, R204 through R207, C204, with an L293 on the switched rail so you can watch the cutoff kill a motor. Matched the BOM against free E-Shop SMD stock and ordered the rest, then wrote the electrical sections of the individual progress report (Nov 6).

Mouser came to \$68.34 for 13 items, including the N16R2 module and the cut-tape ICs. Amazon was \$81.50: N20 12 V motors, wheels, BT2.0 leads, the 2207 1800KV weapon motor, and the camera. Total \$149.84 of a \$150 budget, submitted Nov 5.

Also switched the camera to the OV2640 and locked the N16R2 (quad PSRAM), which keeps IO35 to IO37 free for the ToF lines.

**Week of Nov 9.** Parts landed Nov 11 and 12, and I brought the board up. Pulled the full pin map from the schematic for firmware: ESP32-S3, 2× DRV8874, and the PCA9536 (U601) handling the four ToF XSHUT lines over I2C.

**Bug 1, camera.** With the camera connected the ESP32 wouldn't enter download mode even with BOOT held, so something on the camera side was holding the GPIO0 strap. The ribbon had also landed reversed on J501, putting camera ground on TP501. Cause was a bottom-contact FPC connector where the cable is top-contact. Ordered three Hirose FH12A-24S-0.5SH(55) top-contact parts, same footprint, \$7.02.

**Bug 2, motor rail.** TP203 (VMOTOR) read about 12 V with the cutoff off. A 1 kΩ load pulled it to 0.2 V, which says Q201 is off. So roughly 200 µA of leakage (FET Idss, TVS, DRV8874 VM) is charging C203 at a couple volts per second. Only a few mJ stored, so floating there is harmless. A 2.2 kΩ bleed would pin the off state at about 0.4 V.

**Week of Nov 16.** Grabbed female-to-female 2.54 mm jumpers from the ECE Supply Center for bench wiring.

**Week of Nov 23.** Built the PCB slides for the Nov 29 presentation: two power domains (always-on 3.3 V logic, switchable motor rail), the OV2640 DVP path into the ESP32-S3's LCD_CAM peripheral with series damping on PCLK/XCLK, and the camera's SCCB on its own I2C bus.

**Week of Nov 30.** Resent the E-Shop order for spares, this time with exact counts: 24 items, 132 pieces, passives and LEDs doubled to cover hand-assembly losses. Worked through hot-plugging the LiPo and USB in every order. The D301/D302 Schottky OR makes all of it safe: no ESP32 resets, and USB alone can't reach the motor rail. The real risks are a reversed pack at J201/J202, where the TVS would happily short it, and the rail going live the instant the battery connects if MOTOR_EN is already high. USB alone is marginal for camera plus WiFi.

**Week of Dec 7.** Documented the final board for the report and presentation: ESP32-S3-WROOM-1-N16R2, OV2640 on a 24-pin DVP connector with TLV700 1.5 V/2.8 V LDOs, four ToF sensors behind a PCA9536 XSHUT expander, AP63203 3.3 V/2 A buck, the 2SJ652 cutoff, 2× DRV8874 at a ~2.3 A limit and 20 kHz PWM, and a Hobbywing Skywalker 20A ESC on a 50 Hz PWM header. Ordered spare BMI160 IMU boards Dec 7. 

Awarded ECE 445 Hall of Fame.
