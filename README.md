# Energy Cost of Useful Data in a Battery-Powered LoRaWAN Sensor Node

### A Simulation Study of On-Node Filtering and Adaptive Spreading Factor

*A reproducibility study framed around five papers in the Internet-of-Things literature*

**Jagadeshwara Bhandakavi**
B.Tech. Student, Department of Electronics and Communication Engineering
Amrita Vishwa Vidyapeetham, Nagercoil, India
Bangalore, India · jagadeshwarabhandakavi@gmail.com · December 2026

**Status:** preprint (not peer reviewed). **Licence:** CC BY 4.0.

---

## Read the paper

- **HTML paper (with all figures):** https://lorawan-energy-study-vz8b6j.freebuff.site
- **PDF (9 pages):** [LoRaWAN_Enabled_Useful_Data_Energy_Study.pdf](https://lorawan-energy-study-vz8b6j.freebuff.site/downloads/LoRaWAN_Enabled_Useful_Data_Energy_Study.pdf)
- **PDF on Google Drive:** https://drive.google.com/file/d/1Tff34hU_HBBsHdqOF5_XmOFw9dFRQjSK/view
- **Short link:** https://is.gd/jdSDT8

## Abstract

Battery-powered low-power wide-area network (LPWAN) nodes commonly transmit every sensor reading, even when almost none of those readings carry new information. This paper compares four uplink policies for a single LoRaWAN-class node under an identical traffic model: transmission of every sample at spreading factor SF7; transmission of every sample with a spreading factor selected to meet a link-margin target; gating of transmissions by an on-node classifier with survivors sent at SF7; and gating combined with adaptive spreading factor. Over seven-day simulated runs, sampling once per minute with 2 % of samples constituting reportable events, and 30 repetitions per condition with 95 % confidence intervals, the combined gating-and-adaptation policy reduced the energy per correctly delivered event by 76.9-92.8 % relative to the send-everything baseline while delivering a larger fraction of events (85.0 % versus 66.9 % at a 4 dB link margin). Adapting the spreading factor without gating proved the most expensive configuration tested, at 9.77 J per delivered event, approximately five times the baseline. Increasing the classifier false-alarm rate from 0.1 % to 5 % nearly doubled the energy cost of the gated policy without measurable gain in coverage. The contribution is one of measurement and reproducibility rather than novelty: the reviewed literature treats on-node inference and radio-parameter adaptation largely as separate optimisations and reports energy per transmitted packet, whereas this study reports energy per useful event delivered and evaluates both mechanisms jointly.

**Index Terms** - Battery life, edge inference, Internet of Things (IoT), LoRaWAN, low-power wide-area networks (LPWAN), spreading factor, TinyML, uplink scheduling.

---

## I. Introduction

Consider a soil-moisture sensor on an agricultural site. Every sixty seconds it wakes, reads a probe and transmits the reading. Between irrigation cycles the reading is unchanged in approximately ninety-four of every hundred samples. Three weeks later the node ceases operation: the cell is exhausted, and no alert was ever issued that the field was drying.

The radio behaved exactly as instructed. The failure is one of accounting. Energy was expended announcing that nothing had occurred, and the quantity that matters to the deployment - how much energy does it cost to learn about one thing that mattered? - was never the one being measured.

This paper poses a deliberately narrow question in that spirit. For a node with a fixed sensing task, is it cheaper to filter on the node before spending radio energy, to adapt the radio's modulation to the link, or to do both; and what does each choice cost in coverage? The study is scoped as a simulation, and Section V states plainly what such a result may and may not be used to claim.

## II. Related Work

Five works frame the problem, each contributing one part of the argument.

J. Gubbi et al. [1] set out the cloud-centric IoT vision: ubiquitous sensing, centralised analytics and smart environments. The architecture is drawn from the cloud downwards, and the sensor power budget is treated as largely external to the design problem.

A. Al-Fuqaha et al. [2] survey the enabling protocols - MQTT, CoAP, AMQP and DDS - with a comparison of their overheads. For a battery-operated node, however, protocol framing is rarely the dominant term; the dominant term is how often the transmitter is enabled and for how long it remains on.

W. Shi et al. [3] argue for edge computing: processing data near its source to conserve bandwidth, latency and energy. Applied to a microcontroller, this constitutes the licence to decide on the node what merits transmission.

U. Raza et al. [4] survey LPWAN design goals - long range, low data rate, low energy and low cost - and make explicit that time on air is the scarce resource. A more robust modulation setting purchases range and reliability with seconds of transmission, and seconds are joules.

J. Lin et al. [5] describe the TinyML stack, in which kilobyte-scale models execute inference on microcontrollers with tens of kilobytes of RAM, rendering an on-node gate computationally practical.

Taken together these works imply the strategy tested here: filter on the node, then expend radio energy only on what survives the filter. What they do not supply is a joint comparison. Energy is typically reported per packet transmitted rather than per useful event delivered, and gating and modulation adaptation are evaluated independently. That gap motivates the present study.

## III. System Model and Method

### A. Uplink Policies

Four policies share one sensor model and one traffic trace; only the transmission decision and the spreading factor differ.

- **A** - every sample transmitted at SF7, the tutorial default.
- **B** - every sample transmitted, at the lowest spreading factor expected to clear a 10 dB margin given a noisy signal-to-noise ratio (SNR) estimate.
- **C** - an on-node binary classifier with 95 % sensitivity gates transmission; survivors are sent at SF7.
- **D** - the same gate with adaptive spreading factor, i.e. the combination under test.

### B. Energy and Link Model

Each run simulates seven days at one sample per minute (10,080 samples). Two percent of samples are reportable events; the classifier detects 95 % of them and misclassifies a configurable fraction of nominal samples. Time on air follows the Semtech AN1200.13 formulation for a 125 kHz bandwidth, coding rate 4/5, an eight-symbol preamble and a 20-byte payload. Symbol time and transmit current come from the SX1276 datasheet at 3.3 V; sleep, sensor and on-node inference currents are modelled as constants. A packet is received when the received SNR clears the demodulation floor for its spreading factor by a margin; the margin is swept from 0 dB to 10 dB.

### C. Experiment Design

Each condition runs 30 times with an independent but seeded trace, and all results are reported with 95 % confidence intervals. Energy is accounted per *correctly delivered event*, i.e. per reportable event that reached the receiver, rather than per packet transmitted. A false-alarm sweep from 0.1 % to 5 % tests how tolerant the on-node gate should be.

## IV. Results

At the 4 dB link margin, energy per correctly delivered event was:

- **A** - every sample at SF7: **1.967 J**
- **B** - every sample, adaptive SF: **9.771 J** (the most expensive configuration tested, about five times the baseline)
- **C** - on-node gate, SF7: **0.112 J**
- **D** - on-node gate + adaptive SF: **0.332 J**, i.e. **83.1 % less than A**

Across the swept link margins the combined policy reduced energy per correctly delivered event by **76.9-92.8 %** relative to the baseline, while coverage rose from **66.9 % to 85.0 %**.

![Fig. 1. Energy per correctly delivered event for the four uplink policies across link margin.](https://lorawan-energy-study-vz8b6j.freebuff.site/assets/fig1_energy_per_event.png)

*Fig. 1. Energy per correctly delivered event for the four uplink policies across link margin.*

![Fig. 2. Coverage and false-alarm behaviour.](https://lorawan-energy-study-vz8b6j.freebuff.site/assets/fig2_coverage_and_false_alarms.png)

*Fig. 2. Coverage (fraction of reportable events delivered) and false-alarm response.*

![Fig. 3. False-alarm sensitivity.](https://lorawan-energy-study-vz8b6j.freebuff.site/assets/fig3_false_alarm_sensitivity.png)

*Fig. 3. False-alarm sensitivity: raising the false-alarm rate from 0.1 % to 5 % nearly doubles the energy cost of the gated policy without measurable gain in coverage.*

![Fig. 4. Projected node lifetime on 2 x AA cells.](https://lorawan-energy-study-vz8b6j.freebuff.site/assets/fig4_battery_life.png)

*Fig. 4. Projected life on 2 x AA (2500 mAh) against link margin. The baseline projects to about 2.2 years; the combined policy projects to 4.8 years at 0 dB and up to about 30 years at 10 dB, values that are ceilings of the model rather than field expectations.*

### Summary of findings

1. The cost of a useful event should be measured directly; packet-level accounting flatters any design that transmits inconsequential traffic efficiently, and the policies rank differently under the two metrics.
2. Gating should precede adaptation. Expending radio time to ensure inconsequential traffic arrives intact is the most expensive behaviour observed.
3. A tolerant gate is cheaper than an over-eager one; false alarms cost transmissions, whereas sensitivity to genuine events is the gate's purpose.

## V. Threats to Validity

This study is a simulation rather than a hardware implementation, and the claim it supports is correspondingly narrow.

- **No measured currents.** Energy derives from datasheet figures and an analytic airtime expression. Physical boards add regulator losses, leakage and start-up transients, and physical packets encounter interference not represented here.
- **Single node, no network.** Congestion, duty-cycle limits (which would independently constrain policy B), retransmissions and acknowledgement asymmetry are all omitted.
- **One packet-error model.** The error model is a modelling choice calibrated to yield roughly 1 % error at a 10 dB margin; measured LoRa error rates differ in the tail and under interference.
- **Deliberately naive adaptation.** The margin-targeting controller is simple on purpose, so that policy B is not disadvantaged by a sophisticated controller. A better controller would narrow the gap between B and D.
- **Cloud costs excluded.** Energy per delivered event ignores server-side processing of false positives, which is material at fleet scale.

Within these assumptions the result stands as stated: gating before transmission reduced energy per useful event by 76.9-92.8 % over the tested link conditions. Generalisation beyond that requires the hardware step described in Section VI.

## VI. Conclusion

For a battery-powered LoRaWAN node with a low-information-rate sensing task, the ordering of design choices is unambiguous within the model examined here: gate on the node first, then adapt the radio to the link. Doing both reduced the energy cost of a correctly delivered event by up to 92.8 % relative to transmitting every sample, and did so while increasing coverage. Doing only the second - link adaptation without gating - was the most expensive configuration tested.

The natural continuation is a physical node: an SX1276 module, a current profiler such as an INA219 or a Nordic Power Profiler Kit, and one month of logs from a fixed installation, together with an acknowledgement-based policy that distinguishes lost events from uneventful periods. Such work would test the assumptions that this study is forced to make.

---

## Reproducing the results

All code, parameters and raw results accompany this paper and are released for reproduction and criticism. Runs are seeded; repeated execution reproduces the reported values byte-for-byte (identical SHA-256 digests across two independent runs). Airtime follows Semtech AN1200.13 and currents the SX1276 datasheet.

- Source: https://lorawan-energy-study-vz8b6j.freebuff.site/downloads/lora_energy_experiment.py
- Run log: https://lorawan-energy-study-vz8b6j.freebuff.site/downloads/run_log.txt
- Raw results: https://lorawan-energy-study-vz8b6j.freebuff.site/downloads/summary.json
- Method notes: https://lorawan-energy-study-vz8b6j.freebuff.site/downloads/README.md

## Cite this work

Bhandakavi, J. (2026). *Energy Cost of Useful Data in a Battery-Powered LoRaWAN Sensor Node: A Simulation Study of On-Node Filtering and Adaptive Spreading Factor* [Preprint]. Amrita Vishwa Vidyapeetham, Nagercoil.

```
@misc{bhandakavi2026loraenergy,
  author       = {Bhandakavi, Jagadeshwara},
  title        = {Energy Cost of Useful Data in a Battery-Powered {LoRaWAN} Sensor Node:
                  A Simulation Study of On-Node Filtering and Adaptive Spreading Factor},
  year         = {2026},
  month        = dec,
  howpublished = {Preprint},
  note         = {B.Tech., Department of Electronics and Communication Engineering,
                  Amrita Vishwa Vidyapeetham, Nagercoil, India},
  url          = {https://lorawan-energy-study-vz8b6j.freebuff.site}
}
```

## References

1. J. Gubbi, R. Buyya, S. Marusic, and M. Palaniswami, "Internet of Things (IoT): A vision, architectural elements, and future directions," *Future Gener. Comput. Syst.*, vol. 29, no. 7, pp. 1645-1660, Sep. 2013, doi: 10.1016/j.future.2013.01.010.
2. A. Al-Fuqaha, M. Guizani, M. Mohammadi, M. Aledhari, and M. Ayyash, "Internet of Things: A survey on enabling technologies, protocols, and applications," *IEEE Commun. Surveys Tuts.*, vol. 17, no. 4, pp. 2347-2376, 4th Quart. 2015, doi: 10.1109/COMST.2015.2444095.
3. W. Shi, J. Cao, Q. Zhang, Y. Li, and L. Xu, "Edge computing: Vision and challenges," *IEEE Internet Things J.*, vol. 3, no. 5, pp. 637-646, Oct. 2016, doi: 10.1109/JIOT.2016.2579198.
4. U. Raza, P. Kulkarni, and M. Sooriyabandara, "Low power wide area networks: An overview," *IEEE Commun. Surveys Tuts.*, vol. 19, no. 2, pp. 855-873, 2nd Quart. 2017, doi: 10.1109/COMST.2017.2652320.
5. J. Lin, L. Zhu, W.-M. Chen, W.-C. Wang, and S. Han, "Tiny machine learning: Progress and futures," *IEEE Circuits Syst. Mag.*, vol. 23, no. 3, pp. 8-34, 3rd Quart. 2023, doi: 10.1109/MCAS.2023.3302182.

Semtech application note AN1200.13 and the SX1276 datasheet are cited as technical documentation.

## Note on figures

Figures 1-4 are plots produced by the stored results. Appendix A of the PDF additionally renders the actual source file, console output and reproduces the SHA-256 verification; those images are renders of real terminal output, not operating-system screenshots, and no claim is made that any part of this work was performed in MATLAB.

---

*This repository contains a preprint shared for discussion and citation. It has not been peer reviewed.*
