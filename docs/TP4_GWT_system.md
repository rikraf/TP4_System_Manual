# Timepix4 VCU128 Readout Systems

This memo describes the design of the readout system for the single-chip Timepix4 systems, using the TP4’s Gigabit transmitters (as opposed to using TP4's slow control readout). The FPGA board employed is the VCU128.

There are two ASIC hardware designs:
- the **Single_ETU** board ("Matt's board"), schematic EAG-00233, with a single wire-bonded TP4 ASIC and an FMC connector, to plug directly into the VCU128.  Hardware design is here:https://github.com/rikraf/TP4_Single_ETU-board
- the **TP4_COMPACT** board set, with a single wire-bonded TP4 ASIC on a 62mm round board, an FMCplus board, and an optional flex PCB to join the two, usually exiting a vacuum enclosure. Hardware design is here: https://github.com/rikraf/TP4_compact_hardware

The VCU128 FMC-plus (560-pin) connector can accept either the FMC-plus on the TP4_COMPACT board, or the 400-pin FMC connector on the Single_ETU board.

There are four firmware designs:
-  **TP4_1GbE** which outputs raw data in UDP packets slowly over the VCU128’s 1GbE interface,  https://github.com/rikraf/TP4_1GbE.  This is mainly of legacy interest, or maybe for porting to a new FPGA board which only has a 1GbE interface someday.  Compiled under Vivado 2022.1
- **TP4_1CHIP_RAW_VCU128** which outputs raw data in  UDP packets at very high rate over one 100GbE link. https://github.com/rikraf/TP4_1CHIP_RAW_VCU128.  Compiled under Vivado 2025.2
- **TP4_multipair_VCU128**, same as TP4_1CHIP_RAW_VCU128, but which can use from 2 to 16 input pairs from the TP4 chip https://github.com/rikraf/TP4_multipair_VCU128.  This design will ultimately replace TP4_1CHIP_RAW_VCU128 
- **TP4_1CHIP_CRUNCHED_VCU128** which outputs photon cluster centroids over one 100GbE link. https://github.com/rikraf/TP4_1CHIP_CRUNCHED_VCU128. Compiled under Vivado 2025.2

All systems use the 1GbE for control and housekeeping data.

The Microblaze software for all versions is in a separate repo:
https://github.com/rikraf/TP4_FPGA_software

## Contents

- [Hardware](#hardware)
- [Firmware design](#firmware-design)
  - [Slow Control Interface](#slow-control-interface)
  - [SimpleRx](#simplerx)
  - [100GbE system data handling](#100gbe-system-data-handling)
- [“Crunched” data flow](#crunched-data-flow)
- [Fake Data Generator](#fake-data-generator)
- [Data Formats](#data-formats)
  - [Housekeeping Data Format](#housekeeping-data-format)
  - [Command Data Format](#command-data-format)
  - [Science Data Format, 1GbE system](#science-data-format-1gbe-system)
  - [Science Data Format, 100GbE system](#science-data-format-100gbe-system)
- [Making release files](#making-release-files)
- [MicroBlaze Software](#microblaze-software)
- [Setting up 100Gb NIC, etc.](#setting-up-100gb-nic-etc)
- [The > 1.28 Gb/s problem](#the--128-gbs-problem)

## Hardware

![Photo of the test setup: VCU128 with the single-chip board](images/01_hardware_photo.png)

The photo shows the Single ETU board plugged into the VCU128 FPGA development board from Xilinx. 

### Single ETU Board 
For this board, we use two GWT pairs, one from the TP4 top and one from the bottom to read out the chip (eight are available from each half, though only a subset of those are available on this board, and a minimum of one is required from each half to read out the entire 448-by-512 pixel matrix):

<img src="images/02_gwt_pairs_schematic.png" alt="Schematic excerpt showing the GWT serial output pairs" width="150">



The VCU128 requires a modification to bring a reference clock to the FPGA bank where the Gigabit pairs are received. The programmable oscillator, U95, used to supply one QSFP cage on the VCU128 is connected to the MGTREFCLK0 input pair of bank 124 using a cobbled-on pair of wires (C1187/8 are removed):

![VCU128 reference clock modification, U95 to bank 124 MGTREFCLK0](images/03_vcu128_refclk_mod.png)

![Photo of the wire pair added from U95 to bank 124 on the VCU128](images/04_vcu128_refclk_mod_photo.png)

The oscillator U95 must be changed from its default power-on frequency of 156.25MHz to the necessary 160MHz using the “Board UI” program from Xilinx. This can be made non-volatile, so that the board powers up with this setting. The MGTREFCLK of bank 124 can also supply bank 125.

### TP4_COMPACT board set
All 16 available pairs are brought out of the ASIC.  The **TP4_multipair_VCU128** firmware can be compiled to accept ASIC data on from 2 to 16 high-speed pairs.  The 160MHz reference oscillator is incorporated into the board design, so the kluge described above is not necessary.  The pinout of the FMCplus connector is [here](https://github.com/rikraf/TP4_compact_hardware/blob/master/TP4_Compact_FMC%20PCB/fmc_fpga_PINOUT.xlsx).

# Firmware design

The firmware consists of a Microblaze soft processor system, employing much standard Xilinx IP blocks, and these custom blocks:

- TP4_command_out
- TP4_slow_control_in
- SimpleRx



### Slow Control (Command) Interface

The **TP4_command_out** module receives commands from the Microblaze processor consisting of a 16-bit header, 16-bit register address, and a payload of 16 to 4096 bits; these data are stored in a FIFO.  When commanded, the command is shifted out at 40MHz.

In response, the ASIC sends out a packet of similar size.  The **TP4_slow_control_in** module receives the response and buffers it in a FIFO.  The Microblaze polls the FIFO and reads the response.

### SimpleRx

The SimpleRx block receives the data transmitted by a GWT, aligns and descrambles it, and outputs it as an AXIS (standard Xilinx streaming protocol) data stream.

The SimpleRx is based on the Aurora module from Xilinx, but is greatly stripped down. TP4’s output is not a compliant Aurora stream for several reasons. First, there are several features of Aurora which are not needed or included in the TP4 design:

- Channel Bonding Characters
- Clock Compensation Characters
- Idle Characters

Also, the data order of the 66b words is reversed (MSB first for Aurora, LSB-first for TP4). And the data output is also inverted (not mentioned in the TP4 datasheet).

The TP4 protocol boils down to the 66/64b encoding, and scrambling/descrambling using a 58b self-aligning descrambler. Here’s the HDL hierarchy; the cdc_sync blocks are just single-bit clock domain crossing synchronizers:

![SimpleRx HDL hierarchy](images/06_simplerx_hierarchy.png)

The aurora_64b66b… block is essentially the FPGA’s GTY transceiver “primitive”- the native resource of the FPGA.

#### 64/66b encoding

Each 64b word has a 2b sync header added, which can be either 10 or 01 (depending on whether it is a data word or a control word), thus guaranteeing a transition every 66b. A simple state machine examines the output data words and exercises the RX_GEARBOX_SHIFT control of the GTY receiver to align the output 66b word boundaries such that the sync header is always in the 65:64 bit position. At this point the output data is aligned, and the sync headers are discarded, with 64b data passed to the output. The only control words which are produced are what TP4 calls an IDLE character, but which doesn’t match the IDLE character of Aurora. No matter, all of these control words are suppressed.

![64/66 alignment state machine](images/07_gearbox_alignment_fsm.png)

*64/66 Alignment State Machine*

#### 58b Descrambler

The data in the TP4 is scrambled before transmission for two reasons: first, there need to be a sufficient frequency of transitions in the datastream in order for the clock recovery system to work in the receiver. And second, there needs to be an approximate balance of 1s and 0s in the datastream so that the data lines can be ac-coupled into the receiver (a long series of 1s or 0s would otherwise cause baseline drift and disrupt the data reception). The 58b scrambler turns virtually any input stream into an apparently random output stream. This then needs to be descrambled to recover the original data. This process is self-aligning, in that there is no need synchronize the descrambler to the scrambler:

![58b self-synchronizing descrambler](images/08_descrambler_58b.png)

Because of the reversal of the TP4 bit order, the descrambler used in Aurora needs a simple modification:

![Descrambler HDL modified for TP4 bit order](images/09_descrambler_tp4_bit_order.png)

The 64b data out of the scrambler are passed along with a data_valid signal. A “pass_control_characters” control is provided which, if asserted, will cause all of the IDLE words to be passed along to the output data stream. The TP4 outputs these IDLE words constantly in between data words; this could be useful in debug. The output data is synchronous to the rx_usrclk_out signal from the block, at 1.28Gb/sec bit rate these clocks are 20MHz.

In the 1GbE system, the output streams from two of these SimpleRx blocks go through two clock-crossing FIFOs (necessary to cross the clock domain boundaries between the two rx_usrclk_out clocks and the system 100MHz clock) and then are merged using an axis switch and written into a memory-mapped FIFO (all of this is standard Xilinx IP) from which it is read out by the MicroBlaze processor, and formatted into UDP packets.

![Science data flow in the 1GbE system](images/10_science_dataflow_1gbe.png)

*Science Data Flow in 1GbE system*

### 100GbE system data handling

In the 100GbE system a state-machine based system is used to read out a pair of the SimpleRx blocks, package the data into UDP packets, and pass these to the Xilinx CMAC (hard IP Media Access Controller for 100GbE). The CMAC is connected to one of the QSFP cages on the VCU128. Interface is by 4 GTY pairs (so-called “CAUI-4 mode”), and the transceiver is a 100GBASE-SR4 type (SR for “short reach”, up to 100m of fiber). There are four fibers in each direction, each carrying data at about 26Gb/s.

![100GbE system architecture](images/11_architecture_100gbe.png)

*100GbE system Architecture*

Each SimpleRx block outputs its own clock; at 5.12Gb/s it is 80MHz as shown above. The 100GbE CMAC has an AXIS interface of 512b width operating at 322MHz. The maximum possible data throughput to the CMAC is then 165Gb/s, far in excess of the 103Gb/s line rate of 100Gb Ethernet (there is about 3% overhead related to the 66/64b encoding and the Reed-Solomon Forward Error Correction). The CMAC exerts “back-pressure” to slow down the input data rate to the required speed. I introduced the 200MHz clock domain to make timing closure easier; 200MHz still supports the full 100Gb/s throughput. With just two pairs operating at 5.12Gb/s just 10% of the available output bandwidth is used; with all 16 pairs we can still accomodate the full 16*5.12Gb/s = 82Gb/s. (In fact 160MHz is enough in the middle clock domain).

The output of each SimpleRx is written into a FIFO. A simple state machine controller manages the readout of this pair of FIFOs, reading each one as data becomes available and toggling back and forth as necessary. The 64b output words are accumulated into a 512b word in a shift register. When a complete new 512b word is available it is written into another FIFO which buffers up an entire UDP packet.

![Controller state machine for reading out the two SimpleRx FIFOs](images/12_simplerx_fifo_readout_controller.png)

*Controller for reading out the two SimpleRx FIFOs*

A fake data generator producing pseudo-random output words at a software-settable rate allows testing of throughput and data quality.

A second controller is used to write the data words to the CMAC. Each UDP packet is prefaced by 42B of header information: 14 Ethernet header bytes, 20 IP header bytes, and 8 UDP header bytes. These all fit into a single 64B word, the first word of the packet. Four of the remaining 22 bytes of this first word are used for a 16b packet serial number which increments each packet, and an 11b elapsed time counter, incrementing every 203us, which reports the elapsed time since the last science packet was sent.

There is a timer which wraps every ~416ms and forces a packet transmission at low rates. Packets containing fewer than 1112 8B responses are filled with all-one words, so the readout software can skip the rest of the packet when the first such response is encountered.

The header information is fixed since all of the packets are of the same size (8960 bytes including headers). The header information is written at startup by the Microblaze as a series of 15 32b words.

![Controller state machine for writing UDP packets to the CMAC](images/13_udp_packet_controller.png)

### Fake Data Generator

The system can generate fake data packets at a variable rate by setting the `fake_rate` parameter:

- `fake_rate` = 0, generator off.
- `fake_rate` > 0, output UDP packet rate ~= `fake_rate` \* 5430/sec.

So, for `fake_rate` = 255, that’s 1.38e6 UDP packets/sec of 9000 bytes each, so about 100 Gb/s.

At the maximum setting the output packet rate approximately fills the available 100Gb/s bandwidth. The contents of the packets are a series of LFSR31 values, 64b wide, each repeated 8x.

## “Crunched” data flow

In the TP4_1CHIP_CRUNCHED_VCU128 design the raw data is processed to calculate the centroids of event clusters using the IP modules written by Sequent. The design includes software switches to remove the additional computation when it’s desired to look at raw data.  The designs will be kept separate: the use of multiple pairs for each detector half is not consistent with the centroiding logic, since in order to calculate a centroid all of the photon events must be processed in the same centroider.

A block diagram of the additional logic is shown here

![Crunched data flow block diagram](images/15_crunched_dataflow.svg)

The *Rollover* core extends the Time Of Arrival (TOA) data field from 16 bits (at 25ns resolution, 1.64 ms wrap time) to 48 bits (81 day wrap time) so that the cluster-finding algorithm will not be confused by the wrapping of the value (the clustering algorithm seeks to arrange the pixel values in clusters depending on their XY locations and time-of-arrival: pixel events must happen close together in space and time to be considered part of the same cluster). This core also separates out the “Control” packets from the “Pixel” packets, and outputs them in a separate AXIS stream.

The *PixAddr decode* block decodes the raw 18-bit pixel address into a pair of 9b col and row values.

The *G2B decode* block decodes the 16b TOA value from Gray-encoded to binary. We found that the chip misbehaves when GRAY_ENCODE is turned off (and it draws more current, which is expected).

The *TOT_TOA decode* block combines the raw TOA and TOT (Time Over Threshold) values with the fine and microfine TOA values to produce “Complete” values with 195ps resolution.

The *Gain/OS Correct* block performs a TOT’ = TOT\*k1 + k2 linear correction to the TOT values to allow for equalizing slope and offset of the transfer function on a pixel-by-pixel basis.

The *Centroider* block groups the pixel events into clusters and computes the X- and Y-centroid of each cluster.

There are six software switches to control the dataflow:

- `decode_pixadd`
- `decode_gray`
- `decode_tottoa`
- `rollover_on`
- `gain/os_on`
- `centroid_on`

With all of these set to FALSE, the data should flow through unaltered, as described above in [Science Data Format](#science-data-format-100gbe-system). As these switches are set to TRUE, the data format will change.

With `decode_pixadd` = TRUE, the 18b address field will be decoded into 9b col and row values; other data remains unchanged

With `decode_gray` = TRUE, the TOA value will be passed through the Gray-to-binary decoder; data format will not otherwise change.

With `decode_tottoa` = TRUE, the 45 bits of TOA, TOT, fineTOA, microfineTOA data will be combined, per the datasheet conversion formulas, to a pair of “complete” (195ps resolution) TOA and TOT values, with this data format:

```
col[8:0], row[8:0], pileup[0:0], 4'b0000, CTOA[22:0], CTOT[17:0]
```

With `rollover_on` = TRUE, the TOA value will be extended by 32 bits; if `centroid_on` = FALSE, just 4 of the extended bits will be passed on, producing this data format:

```
col[8:0], row[8:0], pileup[0:0], CTOA[26:0], CTOT[17:0]
```

With `gain/os_on` = TRUE, the CTOT value will be transformed by CTOT’ = CTOT\*k1 + k2, with k1, k2 set uniquely for each pixel

With `centroid_on` = TRUE, the Centroider will do its clustering and centroiding, and the output packets will be 128b wide as follows:

```
7'b0, x_div0, y_div0, toa[54:0], num_pixels[15:0], sum_tot[15:0], X[15:0], Y[15:0]
```

Where:

- `x_div0` and `y_div0` are flags indicating a divide-by-zero error in the computation
- `toa[54:0]` is the 55-bit Time Of Arrival value, in 195ps steps
- `num_pixels[15:0]` is the number of pixels included in the centroid computation for that cluster
- `sum_tot[15:0]` is the sum of the CTOT values of the pixels in that cluster (analogous to total charge)
- `X[15:0]` and `Y[15:0]` are the computed coordinates of the centroid of the cluster


# Data Formats

The 1GbE interface has a fixed IP address of 192.168.1.10 and expects the host to be at 192.168.1.100. Command and command response packets are written to the system’s UDP port 5001; science packets are written to the host’s UDP port 5001 and housekeeping packets are written to port 5002.
## Housekeeping Data Format 

The FPGA sends housekeeping (HK) packets on its own, at a fixed interval, to
UDP port 5002 on the host. They come from a different port than the command
replies (5001). So a logging program such as `HKLOG_tp4.py` can listen to
them while another script owns the command port.

Command 0x20 sets how often packets are sent, and whether they include ASIC
readings (see [ID 0x20: Set HK Interval](#id-0x20-set-hk-interval)). At
power-up the FPGA sends a temperature-only packet about every 5 s. An interval
of 0 stops the packets.

Each packet starts with a 4-byte header, followed by 2-byte values, MS byte
first:

| byte | contents |
|---|---|
| 0 | 0xA5 (marker) |
| 1 | 0x20 (packet type: housekeeping) |
| 2 | Mode: 0 = board temperatures only, 1 = temperatures plus ASIC ADC readings |
| 3 | Reserved, 0 |
| 4+2n – 5+2n | TMP102 temperature, slot n (n = 0–3) |
| 12+2n – 13+2n | ASIC ADC reading n (n = 0–3), mode 1 only |

A mode-0 packet is 12 bytes long, and a mode-1 packet is 20 bytes. Check byte 2
or the packet length before reading the ASIC values.

### Board temperatures

Slot n is the TMP102 at I2C address 0x48 + n. Which sensors are fitted depends
on the board: Single_ETU uses all four slots, and TP4_COMPACT only slot 1 (see
[TMP102 sensors fitted](#tmp102-sensors-fitted)). The slots of sensors that
are not fitted are 0. If an I2C error occurs, the FPGA stops reading, so the
slots after the failed sensor are also 0.

The values are in the TMP102 format: a signed 12-bit value in the top 12 bits,
0.0625 °C per count. Treat the 16-bit value as signed and divide by 256 to get
°C (or shift right by 4 and multiply by 0.0625).

### ASIC ADC readings (mode 1)

In mode 1, the FPGA uses the ASIC's internal ADC to measure four signals from
the center periphery. For each one, it sets the analog mux (register 0xA01A),
triggers a conversion (0xA033), and reads the result (0xA034):

| n | signal |
|---|---|
| 0 | VBG100mV: the bandgap reference |
| 1 | TEMP: the ASIC temperature sensor |
| 2 | PSAN_0: analog supply |
| 3 | PSDG_0: digital supply |

Each reading is the top 16 bits of the 32-bit ADC result, as a signed value.
To convert it to volts:

V = 0.6 + 1.2 × value × 65536 / ((OSR + 1) × OSR)

OSR is the oversampling ratio in ASIC register 0xA031 (`HKLOG_tp4.py` assumes
16384). `HKLOG_tp4.py` also works out the ASIC temperature from the first two
readings:

T (°C) = (V_TEMP − V_VBG100mV) × (−564.4) + 375.9

Mode 1 overwrites register 0xA01A and holds up the FPGA for more than 100 ms
for each packet. See [ID 0x20](#id-0x20-set-hk-interval) before using it during
a measurement.

### Python decoder

```python
import struct

def decode_hk(pkt, osr=16384):
    if len(pkt) < 12 or pkt[0] != 0xA5 or pkt[1] != 0x20:
        return None
    mode = pkt[2]
    temps = [t / 256 for t in struct.unpack('>4h', pkt[4:12])]
    hk = dict(mode=mode, temps_c=temps)
    if mode == 1 and len(pkt) >= 20:
        volts = [0.6 + 1.2 * v * 65536 / ((osr + 1) * osr)
                 for v in struct.unpack('>4h', pkt[12:20])]
        hk['asic_volts'] = volts
        hk['asic_temp_c'] = (volts[1] - volts[0]) * -564.4 + 375.9
    return hk
```

## Command Data Format

Commands are sent out in UDP packets of various lengths, to UDP port 5001.
The first byte (byte 0) of the data payload is the command identifier, the following bytes constitute the command payload.
Several of these reset commands are unused. * indicates more details below.

| identifier | PL size (B)| PL meaning | function |
|---|---|---|---|
| 0x05|0|NA|reset ASIC|
|0x06|0|NA| sequential reset Receiver in FPGA|
|0x07|1|1/0 ON/OFF| Pause Sciencereception|
|0x08|1|1/0 RESET/release| Hold Receiver reset|
|0x09|0|NA|Pulse Receiver FIFO reset|
|0x10|1|fake rate 0-255| Set fake data rate|
|0x11|7|Crunched mode settings| Set up crunched mode switches*|
|0x12|0|NA|Reset Receiver BlockSync SM|
|0x13|0|NA| Pulse the TX_DP reset|
|0x14|0|NA|Pulse the RX_PLL_DP reset|
|0x15|0|NA|Pulse the RX_DP Reset
|0x16|various|Command for ASIC|Write an ASIC register*|
|0x17|various|Address to read|Read an ASIC register*|
|0x18|1|Top/bottom select|Bulk pixel read*|
|0x20|2|HK Interval, HK mode| Set Housekeeping report interval*|
|0x24|0|NA|Read IIC MUX on VCU128 (unused)|
|0x25|0|NA|Set IIC MUX  to '1' (unused)|
|0x26|7|Trip points, config|Set TMP102 over-temperature trip points*|
|0x27|0|NA|Read back TMP102 trip points*|
|0x28|0|NA|Read the TMP102 temperatures*|
|0x29|0|NA|Read the build ID*|
|0x30|0|NA|Open ASIC Shutter|
|0x31|0|NA|Close Shutter|
|0x32|1028|LUT Contents|Set the GAIN Lookup Table*|
|0x33|1028|LUT Contents|Set the OFFSET Lookup Table*|
|0x40|10|Centrioder parameters| Setup centroider*
|0x41|1|DIGPIX bits|Turn DIGPIX outputs on or off*|

### ID 0x11: Set crunched mode switches

Sets the switches that control the crunched data flow (see
[“Crunched” data flow](#crunched-data-flow)), plus the DIGPIX pulse width.
Each switch turns one processing stage on (1) or bypasses it (0).

| byte | contents | switch |
|---|---|---|
| 0 | 0x11 | |
| 1 | Decode the pixel address into column and row | `decode_pixadd` |
| 2 | Decode the TOA from Gray code to binary | `decode_gray` |
| 3 | Combine TOA, TOT, fine and microfine TOA into complete TOA and TOT | `decode_tottoa` |
| 4 | DIGPIX pulse width, 0–255 | |
| 5 | Extend the TOA with the Rollover core | `rollover_on` |
| 6 | Apply the per-pixel gain and offset (commands 0x32, 0x33) | `gain/os_on` |
| 7 | Turn on the centroider and put it in the data flow | `centroid_on` |

Bytes 1–3 and 5–7 must be 0 or 1. The firmware does not mask these values,
so any other value also changes neighbouring control bits.

Every command sets all seven settings, so send the ones you want to keep
along with the one you are changing.

At power-up the settings are: bytes 1, 2, 3, 5 and 6 = 1, DIGPIX pulse width
0x10, centroider off (byte 7 = 0). Turning the centroider on changes the
science data format: see [“Crunched” data flow](#crunched-data-flow).

The FPGA sends no reply.

The centroider switch (byte 7) only works in the crunched-mode firmware
build.

### ID 0x16: Write ASIC reg

Writes data to one ASIC register over the slow-control link. The FPGA sends
the command bytes on to the ASIC almost unchanged. The one exception is the
two bytes that follow the 0xAA header: the host puts a packet serial number
there, and the FPGA replaces it with 0x0000 (the ASIC's "write" code) before
sending.

| byte | contents |
|---|---|
| 0 | 0x16 |
| 1 | 0xAA (ASIC command header) |
| 2–3 | Packet serial number, LS byte first |
| 4–5 | Register address, MS byte first |
| 6… | Register data, MS byte first |

The data after byte 4 is sent in 4-byte groups, so the payload length minus 1
should be a multiple of 4. Pad the data if needed.

Example: `16 AA 01 00 80 71 FF FF` writes 0xFFFF to register 0x8071, with
serial number 1.

After sending the command, the FPGA waits for the ASIC's write response. If
the response comes back and names the same register address, the FPGA sends
an acknowledge packet to the host:

| byte | contents |
|---|---|
| 0 | 0x55 |
| 1 | 0x00 |
| 2–3 | Serial number of the acknowledged write, LS byte first |
| 4–23 | Unused (ignore) |

If no response arrives (timeout is about 0.5 ms, or about 60 ms for register
0xA033), or the response is for the wrong register, the FPGA sends no
acknowledge. It prints an error on the console and adds 1 to its write-error
count. The host should treat a missing acknowledge as a failed write and send
it again.

The serial number should go up by one with each write. If a serial number is
repeated or skipped, the FPGA prints a warning on the console, but it still
carries out the write.

### ID 0x17: Read ASIC reg

Reads one ASIC register and returns its contents to the host.

| byte | contents |
|---|---|
| 0 | 0x17 |
| 1 | N = size of the register, in 32-bit words |
| 2 | 0xAA (ASIC command header) |
| 3–4 | 0x00 0x01 (ASIC "read" code) |
| 5–6 | Register address, MS byte first |
| 7… | Padding, so the payload length minus 2 is a multiple of 4 |

Example: `17 01 AA 00 01 80 71 00` reads register 0x8071, which is one word
long.

Before sending the read, the FPGA clears out anything left in the
slow-control response FIFO. It then waits for the ASIC's reply. It checks
that the reply is a read response and that it names the requested register,
then sends the following packet to the host:

| byte | contents |
|---|---|
| 0 | 0x88 (register readback marker) |
| 1–8 | ASIC response sync word, as 8 ASCII hex characters |
| 9–16 | ASIC response command/address word, as 8 ASCII hex characters |
| 17… | N register data words, 8 ASCII hex characters each |
| last | 0x00 (null terminator) |

The packet is 8·(N+2)+2 bytes long. The register value is sent as text
(for example `"0000FFFF"`), not as binary.

Read commands have no serial number and no acknowledge. If the ASIC does not
reply in time, or replies with the wrong register or with a write response,
the FPGA sends nothing to the host. It prints an error on the console and
adds 1 to its read-error count. The host should use a receive timeout to
detect a failed read.

### ID 0x18: Bulk pixel read

Reads out pixel data in bulk through the slow-control link, by reading the
ASIC's column read-write register (CRW) over and over.

| byte | contents |
|---|---|
| 0 | 0x18 |
| 1 | Bit 0: 0 = bottom half (register 0x4203), 1 = top half (register 0xC203) |

The FPGA sends 32 read requests to the selected register, collects the 32
responses, and sends them to the host as one 1280-byte packet. It does this
113 times, then sends a 4-byte end packet.

Each 1280-byte data packet holds 32 ASIC responses of 40 bytes each. Each
response is 10 32-bit words, exactly as they came from the ASIC: a sync word,
a command/address word, then 8 data words (32 bytes). Each 32-bit word is
sent LS byte first. Unlike command 0x17, the data is binary, not ASCII hex,
and there is no marker byte.

The end packet is the 32-bit word 0xFFFFFFFE, LS byte first (`FE FF FF FF`).

If the 32 responses for a packet don't all arrive in time, the FPGA prints an
error on the console and skips that packet. The host should count the data
packets it receives before the end packet, and treat fewer than 113 as a
failed read.

The whole read takes roughly half a second, during which the FPGA handles no
other commands.

### ID 0x20: Set HK Interval

Sets how often the FPGA sends a housekeeping packet, and what goes in it.

| byte | contents |
|---|---|
| 0 | 0x20 |
| 1 | Interval, in timer ticks of about 1.25 s. 0 = stop sending housekeeping |
| 2 | Mode: 0 = board temperatures only, 1 = temperatures plus ASIC ADC readings |

Example: `20 04 00` sends a temperature-only housekeeping packet about every
5 s. This is also the setting at power-up.

The interval count restarts when this command is received, so the first
packet after the command arrives one full interval later.

In mode 0, each packet contains the four TMP102 board temperature slots
(12-byte packet; see [TMP102 sensors fitted](#tmp102-sensors-fitted)). These are read over I2C and do not use the ASIC, so mode 0 is safe
to use at any time.

In mode 1, the FPGA also reads four analog values through the ASIC's internal
ADC (20-byte packet). Be aware of two side effects:

- To select each signal, the FPGA writes ASIC register 0xA01A (the analog
  output mux) and then triggers the ADC. Any value the host has put in 0xA01A
  is overwritten.
- Each ADC conversion takes about 28 ms, so building a mode-1 packet holds up
  the FPGA for more than 100 ms. Commands that arrive during that time are
  handled only after the packet is sent.

### ID 0x26: Set TMP102 trip points

Sets the over-temperature trip points of the TMP102 board temperature
sensors. The sensors' ALERT outputs drive a hardware interlock.

#### TMP102 sensors fitted

The number of TMP102 sensors depends on the board. The software reads the
board type from the hardware ID in the build ID ROM (see command 0x29):

| board | sensors | I2C addresses |
|---|---|---|
| Single_ETU | 4 | 0x48–0x4B |
| TP4_COMPACT | 1 | 0x49 |

Commands 0x26–0x28 and the HK packets use only the sensors that are fitted.
Replies and HK packets always keep four slots, so slot n is always the sensor
at address 0x48 + n; the slots of sensors that are not fitted are 0. On
TP4_COMPACT the reading is in slot 1. If the ROM is not programmed, the
software assumes Single_ETU.

| byte | contents |
|---|---|
| 0 | 0x26 |
| 1 | Reserved (send 0) |
| 2–3 | T_HIGH, MS byte first |
| 4–5 | T_LOW, MS byte first |
| 6–7 | TMP102 configuration register, MS byte first |

T_HIGH and T_LOW use the TMP102 temperature format: a 12-bit value in the top
12 bits, 0.0625 °C per count. In other words, the 16-bit value is the
temperature in °C × 256. For example, 50 °C is 0x3200.

T_HIGH is the trip point. T_LOW is the point at which the alert clears again
(hysteresis), not a low-temperature alarm.

In the configuration register, keep TM = 0 (comparator mode) and POL = 0
(ALERT active low). Otherwise the hardware interlock will not work.

The same values are written to every sensor fitted. The FPGA sends no reply, but
prints the values it wrote on the console. Use command 0x27 to check them.

### ID 0x27: Read TMP102 trip points

Reads back the T_HIGH and T_LOW trip points from the TMP102 sensors. The
command is a single byte, 0x27. The FPGA replies with an 18-byte packet:

| byte | contents |
|---|---|
| 0 | 0xA5 |
| 1 | 0x27 |
| 2+4n – 3+4n | T_HIGH of sensor n (n = 0–3, address 0x48 + n; 0 if not fitted), MS byte first |
| 4+4n – 5+4n | T_LOW of sensor n, MS byte first |

Values are in the same format as for command 0x26. If an I2C error occurs, the
reply is still sent, but the values from the failed sensor onwards are not
valid.

### ID 0x28: Read TMP102 temperatures

Reads the current temperature from the TMP102 sensors. The command is a
single byte, 0x28. This uses only the I2C bus, not the ASIC, so it is safe to
use at any time. The FPGA replies with a 10-byte packet:

| byte | contents |
|---|---|
| 0 | 0xA5 |
| 1 | 0x28 |
| 2+2n – 3+2n | Temperature of sensor n (n = 0–3, address 0x48 + n; 0 if not fitted), MS byte first |

Values are in the same format as for command 0x26 (°C × 256). If an I2C error
occurs, the reply is still sent, but the values from the failed sensor onwards
are not valid.

### ID 0x29: Read build ID

Returns the build identification block: what gateware and software are
running, on which hardware, and when they were built. The command is a single
byte, 0x29. It uses neither the ASIC nor the I2C bus, so it is safe to use at
any time. The FPGA replies with a 66-byte packet:

| byte | contents |
|---|---|
| 0 | 0xA5 |
| 1 | 0x29 |
| 2–65 | The 64-byte identification block, below |

The block comes from a small ROM in the gateware (`id_rom_AXI`) that is filled
in when the .bit and .mcs files are made (see
[Making release files](#making-release-files)). The MicroBlaze reads it once
at boot and also prints it on the UART. Multi-byte fields are big-endian.
Offsets are from the start of the block, so add 2 for the offset in the reply.

| offset | size | contents |
|---|---|---|
| 0x00 | 4 | Magic, ASCII `TP4I`. Anything else means the ROM was not programmed |
| 0x04 | 1 | Layout version, 1 |
| 0x05 | 1 | Hardware ID: 0 = Single ETU, 1 = TP4_COMPACT. Set from the gateware's WHICH_HW parameter; the software uses it to choose the TMP102 sensors |
| 0x06 | 1 | Hardware revision |
| 0x07 | 1 | Flags: bit 0 = the gateware repo had uncommitted changes; bit 1 = the software repo had uncommitted changes |
| 0x08 | 2 | Gateware compile number (the 12 in 12b) |
| 0x0A | 1 | Software variant letter, ASCII (the b in 12b); 0 if none |
| 0x0B | 1 | Gateware features: bit 0 = crunched data path (the block design has the centroider). The software uses this to decide whether to use the gain/offset LUTs and the centroider. 0 in builds made before this was added, which is correct for them |
| 0x0C | 4 | Build time, Unix seconds (UTC) |
| 0x10 | 4 | Gateware git commit, the first 8 hex digits |
| 0x14 | 4 | Software git commit, the first 8 hex digits |
| 0x18 | 8 | Reserved, 0 |
| 0x20 | 32 | Label, ASCII, NUL-padded, e.g. `TP4_1CHIP_RAW_13a` |

If the software runs on hardware exported before the ROM was added, the block
is all zeros. Software older than this command does not recognise 0x29.

A Python decoder:

```python
import struct, datetime

def decode_build_id(reply):
    blk = reply[2:66]
    if len(blk) < 64 or blk[0:4] != b'TP4I':
        return None
    (ver, board, hw_rev, flags, gw_num, variant, features, t,
     gw_commit, sw_commit) = struct.unpack('>BBBBHcBIII', blk[4:24])
    return dict(layout=ver, board=board, hw_rev=hw_rev,
                crunched=bool(features & 1),
                version=f"{gw_num}{variant.decode().strip(chr(0))}",
                built=datetime.datetime.fromtimestamp(t, datetime.timezone.utc),
                gw_commit=f"{gw_commit:08x}" + ("+" if flags & 1 else ""),
                sw_commit=f"{sw_commit:08x}" + ("+" if flags & 2 else ""),
                label=blk[32:64].rstrip(b'\0').decode())
```

A `+` after a commit means the build was made from a working tree with
uncommitted changes.

### ID 0x32: Set Gain LUT

Loads one column of the per-pixel gain lookup table. The FPGA applies this
gain to each pixel's ToT value when crunched mode is enabled (command 0x11).
The table holds one 16-bit value per pixel, for 448 columns of 512 rows, so a
full load takes 448 commands.

| byte | contents |
|---|---|
| 0 | 0x32 |
| 1 | Unused (send 0) |
| 2–3 | Column number, 0–447, LS byte first |
| 4–1027 | 512 gain values, rows 0 to 511, 2 bytes each, LS byte first |

Gain values are signed fixed-point with 8 fractional bits: 0x0100 = 1.0 and
0x0080 = 0.5. The range is −128.0 (0x8000) to +127.996 (0x7FFF). At power-up every pixel's gain is set to 1.0.

The FPGA sends no reply. A column number above 447 is ignored.

This command only works in the crunched-mode firmware build. In the RAW
build it is ignored.

### ID 0x33: Set Offset LUT

Loads one column of the per-pixel offset lookup table. The packet layout is
the same as for command 0x32, with 0x33 in byte 0 and 512 offset values in
place of the gains.

| byte | contents |
|---|---|
| 0 | 0x33 |
| 1 | Unused (send 0) |
| 2–3 | Column number, 0–447, LS byte first |
| 4–1027 | 512 offset values, rows 0 to 511, 2 bytes each, LS byte first |

Offset values use the same signed fixed-point format as the gains, with 8
fractional bits: 0x0100 = 1.0, 0x6400 = 100.0 and 0xFF00 = −1.0. The range is
−128.0 (0x8000) to +127.996 (0x7FFF). At power-up every pixel's offset is set
to 0.

The FPGA sends no reply. A column number above 447 is ignored.

This command only works in the crunched-mode firmware build. In the RAW
build it is ignored.

### ID 0x40: Set Centroider parameters

Sets the rules the centroider uses to group pixel hits into clusters. This
command does not turn the centroider on: use byte 7 of command 0x11 for that.

| byte | contents |
|---|---|
| 0 | 0x40 |
| 1 | Unused (send 0) |
| 2–3 | Time window: hits closer together in time than this can join the same cluster |
| 4–5 | Distance (EPS): hits closer together than this, in pixels, can join the same cluster. 10 bits, 0–1023 |
| 6–7 | Minimum number of pixels in a cluster |
| 8–9 | Maximum number of pixels in a cluster |

Each value is 16 bits, LS byte first.

At power-up the settings are: time window 5000, distance 10, minimum 1 pixel,
maximum 100 pixels.

The FPGA sends no reply.

This command only works in the crunched-mode firmware build. In the RAW
build it is ignored.

### ID 0x41: Set DIGPIX outputs

Turns the four DIGPIX outputs on or off.

| byte | contents |
|---|---|
| 0 | 0x41 |
| 1 | Bits 0–3: one bit per DIGPIX output, 1 = on. Bits 4–7 are ignored |

The new setting replaces the previous one for all four outputs. The FPGA
sends no reply.



## Science Data Format, 1GbE system

Each UDP science packet payload starts with the identifier byte 0x77 and is followed by N 8-byte data words LSbyte first, for a payload length of 8N+1 bytes and a maximum size of 961 bytes (120 words). Maximum data rate is about 2500 packets/second or 300k pixels/sec. At low rates the system will output a packet every ~ 2 seconds.

## Science Data Format, 100GbE system

Sent to IP address 192.168.4.100, MAC address ff:ff:ff:ff:ff:ff. (There is no ARP functionality, so we use the broadcast MAC address). UDP port 5003, payload size 8918B (so 8960B with 42B of eth, IP, and UDP headers).

A full payload looks like this:

| Payload byte | Contents |
|---|---|
| 0–17 | all zeroes |
| 18–19 | elapsed time, 11b little-endian |
| 20–21 | packet serial #, 16b little-endian |
| 22–29 | ASIC response 0, 64b little-endian |
| 30–37 | ASIC response 1, 64b little-endian |
| … | … |
| 8910–8917 | ASIC response 1111, 64b little-endian |

Total maximum number of TPX4 packets per UDP packet is 1112 = (8918 payload bytes - 22 payload header bytes) / 8

Packets may not always be full, but will always be of the same size. A non-full packet will have the unused part of the packet filled with 0xff, so the software can look for the first 0xffffffffffffffff ASIC response and ignore the rest of the packet.

The format of the 64b ASIC responses is as shown in the TP4 datasheet, Ch 21, e.g.:

![64-bit ASIC response format, from TP4 datasheet ch. 21](images/14_asic_response_format.png)

ASIC responses can be either of DATA or of CONTROL/STATUS type, as described in the datasheet.

When the system is operating in “Raw” data mode (using either the design from the “Main” branch of the repo, or using the “Crunched” branch- see below- with all of the data processing switched off), the data packets appearing in the UDP stream will just be a series of ASIC responses, as described above. Interpretation of the packets is done in software in the host computer.


## Making release files

The .bit and .mcs files carry the build identification block, read back with
command [0x29](#id-0x29-read-build-id). It is written into
the `id_rom_AXI` BRAM of the implemented design by
`scripts/id_rom.tcl` in the gateware repo, so changing it does not need a new
synthesis or implementation run.

One-time setup, for a project that does not yet have the ROM: in the Vivado
Tcl console run `source scripts/add_id_rom_to_bd.tcl`. This adds the module to
the block design at 0x0010_2000, where Vitis sees it as
`XPAR_ID_ROM_AXI_0_BASEADDR`. Then regenerate, implement and export the XSA as
usual, and rebuild the software platform from the new XSA.

For each release, after implementation and after building the software:

```tcl
source scripts/id_rom.tcl
tp4_make_release -gw_num 13 -sw_variant a -board 0 -hw_rev 0 \
    -elf /home/richardraffanti/xilproj/TP4_FPGA_software/TP4_service/build/TP4_raw.elf
```

This opens impl_1, programs the ROM, writes the bitstream, merges the ELF
with `updatemem`, and writes the .mcs (SPIx4, as before). The files go to
`TP4_1CHIP_RAW_V20252.configfiles/TP4_1CHIP_RAW_13a/`: the .bit, .mcs and
.prm, plus `TP4_1CHIP_RAW_13a_id.txt` listing what was put in the ROM. The git
commits are taken from the project's repo and from the repo holding the ELF.
The other options are listed at the top of the script.

Each gateware project has its own copy of `scripts/id_rom.tcl`. They differ in
the default file name and in where the ROM's hardware ID and features bytes
come from:

| project | default name | hardware ID (0x05) | features (0x0B) |
|---|---|---|---|
| TP4_1CHIP_RAW_VCU128 | `TP4_1CHIP_RAW_<NN><v>` | `-board` option | 0 |
| TP4_1CHIP_multipair | `TP4_1CHIP_MP_<NN><v>` | WHICH_HW parameter in the block design | 0 |
| TP4_1CHIP_CRUNCHED_VCU128 | `TP4_1CHIP_CRUNCHED_<NN><v>` | `-board` option | bit 0 set if the block design has the AXIS_CENTROIDER IP |

## MicroBlaze Software

I compiled the firmware without any off-FPGA RAM (“DDR4”) because I thought the DDR4 was causing a problem with the ethernet communication. Not sure about this at this point, but the design is built without external RAM and so is limited to the 512kB of on-chip BRAM. And this means that the software, which needs the LWIP (Light Weight Internet Protocol) for ethernet communication, must have LWIP stripped down to fit in the available memory. Here are the changes I make:

![LWIP BSP settings reduced to fit in on-chip BRAM](images/16_lwip_bsp_settings.png)

## Setting up 100Gb NIC, etc.

Install the NIC in the PC, and the driver- I installed *MLNX_WinOF2-3_20_50010_All_x64.exe*, though it may work with whatever Windows comes with. The NIC should be set to IPv4 address 192.168.4.100, subnet mask 255:255:255:0, no gateway, no DNS. And set the Jumbo packet size to max:

<img src="images/17_nic_jumbo_packet.png" alt="NIC advanced settings: Jumbo packet set to maximum" width="300">

Plug a 100GBASE-SR optical transceiver into the NIC and one into QSFP3 of the VCU128, plug the cable in. Load up the FPGA bitfile (after power cycle this must be done twice and sometimes 3 times to get the 1GbE interface working). You can test the 100GbE interface without any TP4 hardware by using the fake data generator. Send the S1 and K1 commands in `TP4_control.py` (S1 turns science data on, K1 turns fake data on to its lowest rate). Run Wireshark to see the packets:

![Wireshark capture of fake-data UDP packets](images/18_wireshark_fake_data.png)

Note that each set of 8B is repeated 8x. We could do a pretty good error rate test just by comparing the 8 values to each other, and a data flow test by looking at the packet serial numbers to note missing packets. In testing with Wireshark I see that the max packet capture rate is about 80,000/sec on my computer (vs 1.4M/s possible at full line rate)

## The > 1.28 Gb/s problem

I was stuck for a long time on the fact that the system worked when compiled for TP4 output bit rate of 1.28Gb/s but not for 2.56 or 5.12. (But see update below.) I implemented In-system Bit Error Rate (IBERT) modules in the FPGA to examine the signal integrity. These use the “native” data- just whatever happens to be coming into the receiver- to plot “eye diagrams”, showing the smearing of the edges of the received data. These looked very clean at 1.28Gb/s:

![IBERT eye diagrams at 1.28 Gb/s](images/19_ibert_eye_1g28.png)

At higher bit rates the IBERTs stopped working because there was no clock being recovered from the data stream. By inserting a lot of ILA (Chipscope) cores I was able to see that at the higher frequencies the low-level GTY receiver module itself was being held in reset, thus preventing any clock recovery or any other function.

In the [SimpleRx](#simplerx) module discussed above there is a Xilinx IP module called GTY_BLOCK_TOP or GTY_BOT:

![GTY block inside SimpleRx](images/20_simplerx_gty_block.png)

These are generated using the FPGA Transceivers Wizard:

![FPGA Transceivers Wizard settings](images/21_transceivers_wizard.png)

Key parameters here are the 5.12 Gb/s bit rate and the 160MHz reference clock freq. When you generate this module it results in a whole bunch of Verilog HDL files describing all of the stuff that goes around the actual GTY channel primitive (that being the name for the lowest level thing in the FPGA):

![Generated GTY_BLOCK HDL hierarchy](images/22_gty_block_hierarchy.png)

That whole hierarchy is just what is inside of the GTY_BLOCK module. The GTY channel itself is indicated in red, the reset controller in green, the cpll_cal module in red. The receiver has a phase-locked loop called the Channel PLL, CPLL, to multiply the 160MHz reference clock up to the required line rate. In fact at 1.28 Gb/s the CPLL operates at 2.56 GHz and is divided by 2 before being used; at 2.56 and 5.12 it operates at those frequencies. (The PLL being an analog thing, it only has a limited operating range, in this case 2 to 6.5 GHz).

The reset controller sequences several of the reset lines to the GTY channel; it was these that I found were stuck high, preventing any function of the receiver. The cpll_cal module generates a signal called cplllock; this seems to indicate that all is well with the CPLL. This was high for the functioning 1.28 Gb core and low for the 2.56 core. The source code for the cpll_cal module is not very readable being parameterized for a huge number of use cases, and if you synthesize the design and just look at that one module, you see this:

![Synthesized cpll_cal module](images/23_cpll_cal_synthesized.png)

Not sure what this does or why it isn’t doing it, but since the CPLL seems to work fine at 2.56 GHz in the 1.28 Gb/s design it ought to be OK also in the 2.56 Gb/s design. So I decided to just hardwire that cplllock signal high.

In order to edit a Xilinx IP, you need to take it out of the IP control system (you can imagine that it’s not usually good to edit one of the ~50 files that constitute the generated Verilog). You do this by unchecking the “IS_MANAGED” box:

![IS_MANAGED checkbox in IP properties](images/24_is_managed_checkbox.png)

Then you can get in there and edit the HDL. This is the file that needs to be changed- the two indicated lines:

![HDL edit hardwiring cplllock high](images/25_cplllock_hdl_edit.png)

If you want to change something in the IP (bit rate, choice of transceiver, etc) you’d need to check IS_MANAGED, make changes, uncheck IS_MANAGED, generate the IP, then do the edits again

Having done that the design seems to work fine at both 2.56 and 5.12. At 5.12 Gb/s the data eyes still look good:

![IBERT eye diagram at 5.12 Gb/s, top](images/26_ibert_eye_5g12_top.png)

*TOP*

![IBERT eye diagram at 5.12 Gb/s, bottom](images/27_ibert_eye_5g12_bot.png)

## Update in 2026, using Vivado 2025.2
I was able to recompile the firmware under 2025.2 without doing any of that; the hardware works at 5.12Gb/s even without making these changes.  

