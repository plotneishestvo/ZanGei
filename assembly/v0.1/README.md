# ZanGei v0.1 — hand-assembly guide

**Advanced builders only.** Not recommended for beginner or intermediate builders. One hand-built prototype passed a first audio test, but soldering access on both faces is tight and some parts required hand fitting. This guide is for the two-board **ZanGei v0.1** OSH Park build, not a later revision. Use the [BOM](../../bom/v0.1/BOM.md) for values and exact parts, and the [build notes](../../docs/BUILD.md) for the stack, fabrication and power checks.

| Board | Placement views | Parts and access flags |
|---|---|---|
| CORE | [IC side](CORE-front.png) · [back](CORE-back.png) | [CORE CSV](CORE-assembly.csv) |
| CONTROL | [Panel side](CONTROL-front.png) · [CORE-facing side](CONTROL-back.png) | [CONTROL CSV](CONTROL-assembly.csv) |

Front/back means **where the component body sits**, not where the iron goes. The maps are direct views of each named face. The CSV stage labels are the original planning groups, **not** the build order below; use the CSVs to locate parts and flag joints that may be covered. Keep the boards unpowered and the sockets empty. Where parts compete for access, dry-fit both, solder the joint that will become inaccessible first, and inspect and trim before covering it. A courtyard flag is a prompt to inspect, not proof of contact.

## CORE — first build

The working order was front SMD, front diodes and accessible resistors, early back-side work where front parts would block access, then sockets and capacitors, with remaining back resistors later. The recorded batches below show when parts were checked off, not the exact installation order. Dry-fit obstructed back joints before fitting the relevant front part, even if those resistors appear in a later batch.

| Pass | References |
|---|---|
| Front SMD | F603, FB601, Q601 |
| Front diodes and early access work | D301, D302, D303, D304, D401, D601, D602, R315 |
| Accessible front resistors | R201, R203, R207, R208, R209, R302 |
| Empty sockets and power-stack header | U201, U402, J602; then U101, U301, U304 |
| Transistors and remaining front resistors | Q101, Q102, Q201, Q202, Q401, R202, R206 |
| Capacitor passes | C104, C204, C302, C304, C409, C410, C602, C604, C606; then C102, C202, C105, C205, C301, C402, C403; then C404, C601, C603, C607 |
| Other fuses (marked later, installation point not recorded) | F601, F602 |
| More back resistors and coupling capacitors | R114, R214, R306, R401, R403, R406, R413, R601, R602, C101, C106, C201, C206, C401, R102, R304, R402 |
| Remaining resistors and headers | R101, R103, R106, R404, R110, R111, R112, R113, R210, R211, R213, R305, R603, R107, R108, R212, R301, R314, J601, J604 |
| Last parts, deferred until available | R109, C305 |

- Before closing access, check R109 / D301 / C305, R403 / D401 / Q401, and the back resistor tails beneath the U201 and U301 sockets. R109 and C305 went in late on this build because they were missing, not because they should always go last. C305 requires the **2.00 mm** lead pitch of this fabrication snapshot.
- Check transistor pinout, diode bands and electrolytic polarity against the PCB. **C603 positive goes to GND; its negative stripe goes to −12 V.** F603 and FB601 are not interchangeable. U201 (V3205SD) occupies selected contacts in a narrow DIP16 socket, not an ordinary DIP8.

## CONTROL — first build

| Pass | References |
|---|---|
| Accessible front resistors and power socket | R716, R804, R801, R717, R805, R802, J603 |
| Back diodes, then transistor | D402, D403, D702, D703; then Q701 |
| First back resistors | R708, R701, R715, R503, R706, R412, R408, R704, R707 |
| Early ceramics, filter switch and empty sockets | C406, C407, C408, C501, C502, C703, C704, C805, C806, C702; **SW801 before the DIP sockets** U302, U401, U701, U702 |
| Input jack and two pots | J701; then RV301 and RV701 |
| More caps and resistors | C801, C802, C803, C405; then R409, R411 |
| CHARACTER and routing switch batch | R410, RV402, SW201 |
| CV-area resistors | R407, R504, R501, R502 |
| More panel hardware and back parts | R705, C804, RV403, J702, J301, J302, RV401 |
| Final recorded batch | R414, R415, C701, J605, D701, RV404, RV801 |

**Access rules for a repeat build — use these over the batch table:**

1. **SW801 (SOFT/OFF/DARK) before the IC sockets.** The switch and sockets were checked off together, but installing the switch first mattered.
2. **Fit most parts under the pots before fitting the pots.** Solder, trim and inspect both faces first, notably **C806 before RV402** and **C804 before RV801**. Also dry-fit R716 against U701, R804 against R504, and R805 against R503/C502; don't assume every front resistor can go in first.
3. **J701 AUDIO IN and RV403 DRIVE trim compete for iron access.** Do not seat the trimmer flush and then try to solder the jack. In the first build the trimmer had to stay raised to clear access to the jack joints. Inspect R701 and check access to the J605 joints before committing J701, even though J605 was marked later. Verify the raised trimmer still clears CORE, can be adjusted, and has no exposed lead touching nearby metal or copper. There is no prescribed lift height.
4. **RV402 CHARACTER is the tightest pot.** Some lugs on the dual pot had to be filed on the prototype because they nearly touched leads below. This was hand fitting, not a specified modification: remove only what is needed if your dry fit requires it, preserve enough terminal for a sound joint, and remove all filings. Trim the underlying lead tails without damaging their joints and inspect for clearance before and after soldering. Verify no unintended contact with a meter; don't rely on solder mask or component coating.
5. **Use the panel as an alignment check before final soldering.** Loosely dry-fit the whole set of jacks, switches, pots and LED, tack accessible pins, then recheck before finishing. Slightly off-centre hand-soldered controls kept the first prototype panel from fitting. Don't pull the board into position with panel nuts; see [panel fit notes](../../mechanical/README.md).

Before inserting ICs, inspect hidden joints, check for shorts between all rails and ground and between rails, verify stack connector alignment and ribbon polarity, and follow the [first-power precautions](../../docs/BUILD.md#assembly-and-power-precautions). First audio on one prototype does not clear another assembly for rack power.
