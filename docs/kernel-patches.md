# Kernel patches of this port

The series is in `xnu-8796/patches/` and the CI applies it in order on xnu-8796.141.3. `0001`-`0082` come from the UniXNU-cepheus base; `0083` is
disabled (touch controller of the Pad 5). This page lists the ones added here.

"Tested" means on the Mi 9. The commit messages of the latest patches say "untested on the phone" because they were written before the test.

## Start, buttons, touch and USB

| Patch | What it does |
| --- | --- |
| `0084` | Volume up on the PM8150 (wrong pin; corrected by `0095`) |
| `0085` | iBoot stage 2 version symbol |
| `0086`-`0093` | Debug marks through the kernel start |
| `0094` | AppleKeyStore personality |
| `0095` | Volume up on the right pin; the three buttons reach iOS |
| `0096`-`0105` | Touch: probe, ST FTS driver, I²C over GPIO and diagnostics |
| `0106` | Touches from the PC over UDP |
| `0107` | Touch chip console |
| `0108` | Correct protocol of the touch chip |
| `0110` | USB works again after a detach and attach |

## GPU and Metal

| Patch | What it does | Tested |
| --- | --- | --- |
| `0109`, `0111` | G0: register console and a larger clock window | Yes |
| `0112` | G1: CX domain and GMU clocks | Yes |
| `0113`-`0117` | G2: GMU memory unit, clock, guarded read and write console | Yes |
| `0118` | Read-only TrustZone queries | Yes |
| `0119` | G3: windows for the PDC, cmd-db and the GPU core | Yes |
| `0120` | G4: command processor start and zap shader through TrustZone | Yes |
| `0121` | D1: whole power-up without the PC (`cepheusgpu=1` or `g auto`) | Yes |
| `0122` | cmd-db names as measured on the phone | Yes |
| `0123` | D2: jobs with a fence, a time limit and an optional interrupt | Yes |
| `0124` | `IOAcceleratorES` service that iOS looks for (`cepheusmetal`) | Yes |
| `0125` | D3: reset after a hang and protected registers | Yes |
| `0126` | Plugin volume in `cust`, mounted on `/Developer` with `cepheusmetal=2`; the root volume is not touched | Yes |
| `0127` | D4: one GPU address space per process | Yes |
| `0129` | D5: iOS processes can open the GPU (`cepheusuc=1`) | Yes |
| `0133` | A process lends its own memory to the GPU, so it can draw into a screen surface | Yes |

## CPU, memory and input delay

| Patch | What it does | Tested |
| --- | --- | --- |
| `0128` | Measures the CPU clocks and raises them (`cepheuscpumhz`) | Yes |
| `0130` | Temperature guard and screen timing | Readings yes; the 85 °C step-down has not been reached |
| `0131` | Faster touch reads and a steady 60 Hz beat | Yes |
| `0132` | Big cores first (`cepheusbig`), input delay and CPU use per process | Yes; no visible gain |
| `0134` | Input trace (`cepheustrace`) and a change to big cores first | Yes; it felt slower, so both are turned off by argument |
| `0135` | Page flush above 4 GiB keeps the whole address; needed for 3 GB | Yes, no panic |

New patches start at `0136`. A push that touches `xnu-8796/patches/` starts a kernel build.
