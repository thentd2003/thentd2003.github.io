# Self-Healing BeagleY-AI Cluster Server

**ENSC 351 (Embedded and Real-Time Systems) Final Project: 4-person team, demoed December 2026**

A small fault-tolerant web server built from four BeagleY-AI boards. One board is the load balancer and the other three are workers. To a client it looks like a single web server, but requests are shared between the workers. If a worker crashes or freezes, the load balancer stops sending it traffic, and the load balancer's Cortex-R5F real-time core cuts and restores the worker's power to reboot it. Because recovery runs on the R5 and not on Linux, it still finishes even if Linux on the load balancer hangs.

![Demo day: the cluster, LED status ring and live dashboard](images/cluster-server-demo-day.jpg)

## How it works

1. All four boards sit on a gigabit Ethernet switch. Client requests are forwarded to workers over TCP.
2. Each worker sends a UDP heartbeat every 500 ms carrying its CPU load and temperature. The load balancer also reads each worker's 5V current through an INA219 sensor over I2C.
3. The load balancer picks the least-loaded healthy worker for each request, retries failed requests elsewhere, and marks a worker dead when its heartbeats stop.
4. When a worker has been dead long enough, Linux asks the R5 core to power-cycle it through a shared-memory mailbox.
5. The R5 cuts that worker's 5V through a relay for 5 s, waits 1 s, then holds a 10 s cooldown. The worker reboots and rejoins the cluster on its own.
6. A 24-LED WS2812 ring (6 LEDs per node) shows every node's state, and also shows when Linux on the load balancer has stopped responding for 3 s.

![Four BeagleY-AI boards, relay module, current-sensor board and LED ring on the bench](images/cluster-server-bench.jpg)

## My Contribution

I owned the real-time core side of the system, the web dashboard and the test suite.

### R5 real-time firmware (Zephyr, C)

- **Relay state machine.** One 10 ms loop with a small state machine per worker. All timing comes from the R5's own counter, so once a power cycle starts it always completes, even if Linux freezes halfway through.
- **Lock-free Linux to R5 mailbox.** A 4 KB region in the R5's tightly-coupled memory where every 32-bit word has exactly one writer (Linux or the R5), so the two processors never need a shared lock. Power-cycle requests are counters rather than flags: Linux increments `requested`, and the R5 copies it into `accepted` when it starts and `done` when it finishes, so a request can't be lost or handled twice.
- **WS2812 LED driver.** The LEDs need pulses accurate to about 150 ns, only a few clock cycles at 25 MHz, so bits are timed by counting CPU cycles with interrupts disabled.
- **Fail-safe wiring.** Relays switch through their normally-closed contacts, so if the R5 or relay module loses power, the workers keep running.

### Host tools and testing

- `r5ctl` debug tool and a PC simulator of the R5. All of the R5's decision logic is plain C with no hardware calls, so it could be unit-tested on a PC before going on the board: **161/161 unit tests pass**.
- A **41-check R5/driver test** that passed on the real board.

### Web dashboard (Node.js, no npm packages)

Runs on the load balancer and shows each worker's state, CPU load, temperature, current and share of traffic, plus the R5's relay and LED ring status. It has a built-in load generator, buttons to stress or crash a worker, an automatic power-cycle option, a simulation mode for rehearsing without hardware, and **nine one-click end-to-end tests**, such as "crash a worker under load and get 0 failed requests" and "power-cycle a worker while Linux on the load balancer is hung".

![Relay module, INA219 current-sensor board and WS2812 ring wired to a BeagleY-AI](images/cluster-server-relay-ring-wiring.jpg)

## Debugging highlights

| Problem | Cause and fix |
|---|---|
| Workers stuck in boot loops after a power cycle | Measured a 2.6 Ω drop across thin jumper wires on the 5V line; replaced them with thicker wire |
| `sleep` calls on the R5 never returned | The timer interrupt isn't routed to this R5 on the BeagleY-AI; wrote a polling time base instead |
| R5 timing ran 1.3× too fast | The counter is actually 25 MHz, not the configured 19.2 MHz; measured it and fixed the config |
| R5 couldn't drive two relay pins | The SPI0 device-tree overlay was claiming the same pins; removed it |
| LED ring only showed white | Board was running old firmware, and the newer kernel needed a resource table in the image; rebuilt with OpenAMP enabled |

## Results

- Demoed successfully: crashing a worker under load gave **0 failed requests**, and a worker power cycle **completed with Linux on the load balancer hung**.
- Functional tests 1 to 7 passed on the real cluster; 41/41 R5/driver checks passed on the board.

![LED status ring lit green with all nodes healthy](images/cluster-server-led-ring.jpg)

## Known limitations

- The R5 can't be stopped from Linux, so loading new R5 firmware needs a reboot (a standby mode was started but not finished).
- The load balancer is a single point of failure; a second load balancer was out of scope.
- Any local user can write to the driver and power-cycle a worker, and heartbeats aren't authenticated. A real product would need access control and signed heartbeats.

## Hardware

| Part | Qty | Purpose |
|---|---|---|
| BeagleY-AI (TI AM67A SoC) | 4 | 1 load balancer + 3 workers |
| INA219 current sensor breakout | 3 | Each worker's 5V current, read over I2C |
| Opto-isolated relay module | 1 (3 channels used) | Cuts a worker's 5V during a power cycle |
| WS2812B 24-LED ring, 330 Ω resistor, 1N4001 diode | 1 | Node status display; the diode drops the ring supply to ~4.3 V so the R5's 3.3 V data line works |
| Gigabit Ethernet switch | 1 | Cluster network |

## Software

C (Zephyr RTOS with OpenAMP for the R5, Linux user space and a kernel driver), JavaScript/HTML/CSS for the dashboard, and shell for the test scripts. TI's remoteproc framework loads and starts the R5 firmware from Linux.
