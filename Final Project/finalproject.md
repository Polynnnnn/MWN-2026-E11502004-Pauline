# Final Project Report: Density-Aware Contention Window (DACW) in IEEE 802.11e EDCA (`ns-3.48`)

## 1. Problem and Motivation
Wi-Fi networks using IEEE 802.11e EDCA split traffic into four Access Categories (`AC_VO`, `AC_VI`, `AC_BE`, and `AC_BK`). Each category uses its own Arbitration Inter-Frame Space Number (`AIFSN`) and contention window bounds ($CW_{\min}$ and $CW_{\max}$).

Static EDCA settings create clear problems as more stations ($N$) join the network. High-priority voice (`AC_VO`) starts with a small minimum window ($CW_{\min} = 3$). When many stations send packets at the same time, stations pick overlapping backoff slots and collide more often.

At the same time, low-priority traffic suffers heavily once the channel fills up. Best Effort (`AC_BE`) and Background (`AC_BK`) lose almost all their packets because queues fill up and drop frames before transmission.

To address this, I designed and tested **DACW (Density-Aware Contention Window)**. DACW changes $CW_{\min}$ and $CW_{\max}$ in three steps as station density $N$ grows. The goal is to lower collisions under high contention while keeping QoS behavior clear and measurable.

## 2. Related Work
Mangold et al. (2003) studied IEEE 802.11e EDCA throughput and delay across different station counts and traffic loads. Their work explains how priority classes behave under light load and how contention grows near saturation.

Prior research on dynamic contention window adaptation adjusts $CW_{\min}$ or $CW_{\max}$ based on network load or collision feedback. Wider windows reduce collisions when density is high. However, wider windows can also add waiting time before a packet is transmitted.

## 3. System Model
My simulation models a simple IEEE 802.11a wireless cell (Basic Service Set) on a single channel. It includes 1 Access Point (AP) and $N$ wireless stations (STAs), where $N$ ranges from $1$ to $16$.

Every station sits $1\text{ m}$ away from the AP. Placing all nodes at $1\text{ m}$ removes path loss and hidden-node effects. This setup lets me isolate and study pure MAC contention.

Each station runs 4 separate UDP Constant Bit Rate (CBR) uplink flows. Each flow sends at $1\text{ Mbps}$ using $512\text{-byte}$ payloads. Traffic is mapped to access categories using Type-of-Service (ToS) values: `AC_VO` (Voice, ToS `0xC0`, `AIFSN = 2`, queue max delay `100 ms`), `AC_VI` (Video, ToS `0x80`, `AIFSN = 2`, queue max delay `100 ms`), `AC_BE` (Best Effort, ToS `0x00`, `AIFSN = 3`), and `AC_BK` (Background, ToS `0x20`, `AIFSN = 7`).

I evaluate four metrics to compare configurations fairly. Aggregate throughput measures total received application data per category in Mbps over the $9\text{ s}$ steady-state window ($1\text{ s}$ to $10\text{ s}$). Mean end-to-end delay measures average delivery delay in ms for received packets using `FlowMonitor`.

Packet loss ratio measures the percentage of transmitted packets that do not arrive. Jain's Fairness Index (JFI) measures how evenly throughput is shared across the four access categories ($x_1, x_2, x_3, x_4$):

$$\text{JFI} = \frac{\left(\sum_{i=1}^{4} x_i\right)^2}{4 \sum_{i=1}^{4} x_i^2}$$

A Jain index near $1.0$ means throughput is balanced across categories. A lower index means some categories get much more throughput than others.

## 4. `ns-3` Setup and Workflow Since A3/A4
This final project builds directly on my earlier assignments. In A3, I set up the four traffic categories, `FlowMonitor` delay and packet loss calculations, 95% Student-$t$ confidence intervals, and Jain's Fairness Index in Python.

In A4, I reproduced baseline IEEE 802.11e EDCA behavior across $N = 1$ to $16$ stations. For the final project, I restructured the simulation code into `scratch/edca-dacw-experiment.cc` with command-line options (`--nStas`, `--dacw`, `--rtsCts`, `--outFile`, `--RngRun`) to run repeatable multi-seed experiments.

All experiments run in `ns-3.48` on macOS using IEEE 802.11a and `ConstantRateWifiManager` (`24 Mbps` data rate and `6 Mbps` control rate). I set `FrameRetryLimit = 4` and disabled frame aggregation (`BE/BK/VI/VO_MaxAmpduSize = 0` and `MaxAmsduSize = 0`).

Each simulation runs for $10\text{ s}$ ($1\text{ s}$ warm-up and $9\text{ s}$ measurement) across **10 random seeds** (`RngRun = 1..10`) for every density $N = 1,\dots,16$. Experiment 1 (`final_exp1_no_rts.csv`) runs with RTS/CTS disabled to measure throughput, packet loss ratio, and Jain's Fairness Index. Experiment 2 (`final_exp2_rts.csv`) runs with RTS/CTS enabled (`RtsCtsThreshold = 0`) to measure mean packet delay.

## 5. Baseline Reproduction (A4)
When I ran the baseline EDCA setup across $N = 1$ to $16$, I observed three clear regimes. In the unsaturated regime ($N = 1$ to $3$), `AC_VO`, `AC_VI`, and `AC_BE` each meet their offered rate through $N = 3$ (around $2.96\text{--}2.98\text{ Mbps}$). Meanwhile, `AC_BK` starts losing packets at $N = 3$ ($0.78\text{ Mbps}$, $74.1\%$ loss) because its `AIFSN = 7` gives it lower channel access priority.

At $N = 4$, total offered load reaches $16\text{ Mbps}$ and saturation begins. `AC_BE` drops to $1.30\text{ Mbps}$ ($67.5\%$ loss) and `AC_BK` drops to $0.13\text{ Mbps}$ ($96.8\%$ loss), while `AC_VO` and `AC_VI` reach about $3.85\text{ Mbps}$ and $3.84\text{ Mbps}$.

In the congested regime ($N \ge 6$), `AC_BK` drops to $0.00\text{ Mbps}$ ($100.0\%$ loss) and `AC_BE` falls to $0.02\text{ Mbps}$ ($99.8\%\text{--}99.9\%$ loss). Under heavy contention, `AC_VO` flattens near $5.79\text{--}5.88\text{ Mbps}$ and `AC_VI` flattens near $5.30\text{--}5.35\text{ Mbps}$.

## 6. Modification: DACW and Debugging the `ns-3.48` Override Bug
DACW applies a three-tier contention window policy based on station count $N$. Tier 1 ($N \le 3$) keeps standard EDCA bounds (`AC_VO`: $3/7$, `AC_VI`: $7/15$, `AC_BE`: $15/1023$, `AC_BK`: $15/1023$). Tier 2 ($4 \le N \le 8$) sets `AC_VO` to $7/15$, `AC_VI` to $15/31$, and `AC_BE` to $11/511$ while keeping `AC_BK` at $15/1023$. Tier 3 ($N \ge 9$) sets `AC_VO` to $15/31$, `AC_VI` to $31/63$, and `AC_BE` to $15/511$ while keeping `AC_BK` at $15/1023$.

My first DACW test produced identical numbers for Baseline and DACW (`5.88 -> 5.88 Mbps` and unchanged Jain scores). Inspecting `src/wifi/model/ap-wifi-mac.cc` showed why this happened in `ns-3.48`.

In `ns-3.48`, `ApWifiMac::GetEdcaParameterSet()` builds the EDCA parameter set advertised by the AP in Beacon frames. It reads `m_cwMinsForSta` and `m_cwMaxsForSta`, which are exposed through the **`CwMinsForSta`** and **`CwMaxsForSta`** attributes. Simply calling `SetMinCw()` on `QosTxop` was not enough because the AP advertised default parameters to associated stations.

After setting `CwMinsForSta` and `CwMaxsForSta` on `ApWifiMac` (for example `"VO 7; VI 15; BE 11; BK 15"`) alongside `QosTxop` updates, DACW worked as intended. A quick check at $N = 12$ immediately showed `AC_VO` rising from `5.71` to `6.97 Mbps` and `AC_BE` rising from `0.025` to `0.139 Mbps`.

## 7. Results (Baseline $\rightarrow$ DACW)

| Stations ($N$) | Metric | `AC_VO` | `AC_VI` | `AC_BE` | `AC_BK` | Jain Fairness |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **$N = 1$** | Throughput (Mbps) | $1.00 \rightarrow 1.00$ | $1.00 \rightarrow 1.00$ | $1.00 \rightarrow 1.00$ | $1.00 \rightarrow 1.00$ | $1.000 \rightarrow 1.000$ |
| | Loss Ratio (%) | $0.0\% \rightarrow 0.0\%$ | $0.0\% \rightarrow 0.0\%$ | $0.0\% \rightarrow 0.0\%$ | $0.1\% \rightarrow 0.1\%$ | |
| | Delay w/ RTS/CTS (ms) | $0.4 \rightarrow 0.4$ | $1.0 \rightarrow 1.0$ | $1.5 \rightarrow 1.5$ | $1.8 \rightarrow 1.8$ | |
| **$N = 3$** | Throughput (Mbps) | $2.96 \rightarrow 2.96$ | $2.97 \rightarrow 2.97$ | $2.98 \rightarrow 2.98$ | $0.78 \rightarrow 0.78$ | $0.867 \rightarrow 0.867$ |
| | Loss Ratio (%) | $1.2\% \rightarrow 1.2\%$ | $1.1\% \rightarrow 1.1\%$ | $0.8\% \rightarrow 0.8\%$ | $74.1\% \rightarrow 74.1\%$ | |
| | Delay w/ RTS/CTS (ms) | $1.7 \rightarrow 1.7$ | $2.5 \rightarrow 2.5$ | $453.6 \rightarrow 453.6$ | $482.3 \rightarrow 482.3$ | |
| **$N = 4$** | Throughput (Mbps) | $3.85 \rightarrow 3.92$ | $3.84 \rightarrow 3.92$ | $1.30 \rightarrow 2.16$ | $0.13 \rightarrow 0.05$ | $0.665 \rightarrow 0.714$ |
| | Loss Ratio (%) | $3.8\% \rightarrow 2.0\%$ | $3.9\% \rightarrow 2.1\%$ | $67.5\% \rightarrow 46.0\%$ | $96.8\% \rightarrow 98.7\%$ | |
| | Delay w/ RTS/CTS (ms) | $2.3 \rightarrow 3.1$ | $3.5 \rightarrow 5.5$ | $478.1 \rightarrow 473.6$ | $480.2 \rightarrow 480.8$ | |
| **$N = 6$** | Throughput (Mbps) | $5.16 \rightarrow 5.65$ | $5.35 \rightarrow 5.71$ | $0.05 \rightarrow 0.32$ | $0.00 \rightarrow 0.00$ | $0.505 \rightarrow 0.528$ |
| | Loss Ratio (%) | $13.9\% \rightarrow 5.8\%$ | $10.7\% \rightarrow 4.8\%$ | $99.2\% \rightarrow 94.7\%$ | $100.0\% \rightarrow 99.9\%$ | |
| | Delay w/ RTS/CTS (ms) | $5.5 \rightarrow 10.2$ | $11.7 \rightarrow 20.3$ | $448.2 \rightarrow 468.4$ | $260.0 \rightarrow 411.0$ | |
| **$N = 8$** | Throughput (Mbps) | $5.88 \rightarrow 6.59$ | $5.33 \rightarrow 5.84$ | $0.02 \rightarrow 0.10$ | $0.00 \rightarrow 0.00$ | $0.500 \rightarrow 0.506$ |
| | Loss Ratio (%) | $26.5\% \rightarrow 17.6\%$ | $33.3\% \rightarrow 27.0\%$ | $99.8\% \rightarrow 98.8\%$ | $100.0\% \rightarrow 100.0\%$ | |
| | Delay w/ RTS/CTS (ms) | $23.5 \rightarrow 35.8$ | $41.8 \rightarrow 44.4$ | $384.2 \rightarrow 452.3$ | $271.9 \rightarrow 211.9$ | |
| **$N = 12$** | Throughput (Mbps) | $5.88 \rightarrow 6.95$ | $5.32 \rightarrow 5.99$ | $0.02 \rightarrow 0.11$ | $0.00 \rightarrow 0.00$ | $0.500 \rightarrow 0.506$ |
| | Loss Ratio (%) | $51.0\% \rightarrow 42.1\%$ | $55.6\% \rightarrow 50.1\%$ | $99.8\% \rightarrow 99.0\%$ | $100.0\% \rightarrow 100.0\%$ | |
| | Delay w/ RTS/CTS (ms) | $29.9 \rightarrow 59.0$ | $45.8 \rightarrow 55.6$ | $335.8 \rightarrow 448.0$ | $196.9 \rightarrow 368.6$ | |
| **$N = 16$** | Throughput (Mbps) | $5.79 \rightarrow 6.87$ | $5.30 \rightarrow 5.98$ | $0.02 \rightarrow 0.10$ | $0.00 \rightarrow 0.00$ | $0.501 \rightarrow 0.505$ |
| | Loss Ratio (%) | $63.8\% \rightarrow 57.0\%$ | $66.9\% \rightarrow 62.6\%$ | $99.9\% \rightarrow 99.4\%$ | $100.0\% \rightarrow 100.0\%$ | |
| | Delay w/ RTS/CTS (ms) | $27.2 \rightarrow 65.2$ | $42.1 \rightarrow 59.8$ | $409.3 \rightarrow 444.3$ | $372.4 \rightarrow 327.8$ | |


<img width="2000" height="1100" alt="image" src="https://github.com/user-attachments/assets/2f10c930-85ef-4fbb-b8fc-6e21bf2d4ff6" />

Across `fig1_throughput.png` and `fig2_loss.png`, DACW clearly improves throughput and lowers packet loss once $N \ge 4$. At $N = 12$, `AC_VO` throughput increases from $5.88$ to $6.95\text{ Mbps}$ ($+18.2\%$), and packet loss drops from $51.0\%$ to $42.1\%$. `AC_VI` throughput increases from $5.32$ to $5.99\text{ Mbps}$, and packet loss drops from $55.6\%$ to $50.1\%$. At $N = 4$, `AC_BE` throughput rises from $1.30$ to $2.16\text{ Mbps}$ while loss falls from $67.5\%$ to $46.0\%$.

<img width="2000" height="1100" alt="image" src="https://github.com/user-attachments/assets/0ed15340-f34c-4bc2-9980-5b5c9d7b7396" />


<img width="2400" height="1000" alt="image" src="https://github.com/user-attachments/assets/bc639603-0238-446b-9970-f4467d4459a6" />

In `fig3_delay_fairness.png` (left), widening contention windows increases mean packet delay under RTS/CTS because stations wait longer in backoff. At $N = 12$, `AC_VO` delay increases from $29.9$ to $59.0\text{ ms}$, and at $N = 16$ it increases from $27.2$ to $65.2\text{ ms}$. This highlights a clear engineering trade-off between fewer collisions/higher throughput and higher delay.

In `fig3_delay_fairness.png` (right), Jain's Fairness Index improves at $N = 4$ ($0.665 \rightarrow 0.714$) and $N = 6$ ($0.505 \rightarrow 0.528$) as `AC_BE` gains more throughput. For $N \ge 8$, fairness stays around $0.505\text{--}0.506$ because `AC_BK` (`AIFSN = 7`) still gets almost zero throughput under heavy load.

## 8. Limitations and Future Work
DACW selects its tier using the configured station count $N$ rather than measuring live collisions or channel busy time. In a real network, an access point would need to estimate contention dynamically as stations join and leave.

The simulation also uses a simplified topology with static stations at $1\text{ m}$, a fixed `24 Mbps` data rate, and constant UDP CBR traffic. Hidden nodes, mobility, or bursty and TCP traffic could produce different behavior.

Finally, `FlowMonitor` computes mean delay over delivered packets only. Packets dropped due to queue limits or retry exhaustion are excluded from that average.

Future work can replace the static $N$ rules with an online collision-rate estimator so DACW adapts automatically to changing channel conditions.
