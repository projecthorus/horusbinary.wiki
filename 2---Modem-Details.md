The `horus_demod` modem used by Horus Binary supports the following signal types:

### MFSK - Horus Binary Packets
Horus Binary packets take the form:
```
<preamble><unique word><payload>
where
<preamble> = 0x1B1B1B1B
<unique word> = 0x2424
```
The payload consists of a 22-byte long binary packet, encoded with a Golay (23,12) code, and then interleaved and scrambled, for a total encoded length of 43 bytes. The binary packet format is [available here](https://github.com/darksidelemm/RS41HUP/blob/master/main.c#L72), and the golay-encoding/interleaving/scrambling is performed by [horus_l2_encode_packet](https://github.com/darksidelemm/RS41HUP/blob/master/horus_l2.c#L117).

At the start of a packet is a Payload ID (one byte). A lookup table for payload IDs is [located here](https://github.com/projecthorus/horusbinary/blob/master/payload_id_list.txt). **If you are going to fly your own payload using this mode, you must get a payload ID allocated for your use. This can be done by submitting an issue or a pull request to this repository, or e-mailing me at vk5qi (at) rfhead.net**

Packets are then transmitted using **4FSK modulation**, at **100 baud**. Symbols are encoded 'naturally', not grey-coded, i.e. symbol 0 = 00, 1 = 01, 2 = 10, 3 = 11. The spacing of the four tones is not critical - as long as they are fully contained within the receiver passband the modem will find and demodulate the signal.

A worked example for generating and encoding these packets is available in the [RS41HUP](https://github.com/darksidelemm/RS41HUP/blob/master/main.c#L401) repository.

### RTTY (UKHAS-Standard Sentences)
[UKHAS-standard](https://ukhas.org.uk/communication:protocol) telemetry sentences sent via RTTY can also be decoded by this modem, which slightly better performance than fldigi. This telemetry take the general form:
```
$$$$$CALLSIGN,other,fields,here*CRC16\n
```
Note the use of five (5) '$' symbols at the start of the sentence. This is used as a 'unique word' for packet detection, and must be present. Other quantities of '$'s will result in the packet *not* being detected.

Only RTTY telemetry with the following parameters are supported:
* Baud Rate: 100
* Tone Spacing: 150 to ~1 kHz will work
* Encoding: ASCII 7N2 (7-bit ASCII, no parity, 2 stop bits)
* CRC: CRC16-CCITT

To enable RTTY demodulation, you will need to replace `-m binary` with `-m rtty` in the supplied startup scripts.