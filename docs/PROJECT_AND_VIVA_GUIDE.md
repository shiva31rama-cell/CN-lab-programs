# Computer Networks Lab Programs — Project and Viva Guide

## 1. Explain the repository in simple words

This repository is a practical collection for studying Computer Networks. Most programming experiments have equivalent Java and Python implementations, so the same networking idea can be practised in two languages. Some experiments are demonstrations of external tools such as Wireshark, Nmap and NS-2 rather than ordinary standalone programs.

A short explanation:

> “I organised Computer Networks lab experiments by topic and provided Java and Python versions where a programmatic implementation is appropriate. The repository covers framing, error detection, reliable data transfer, traffic shaping, routing, and tool-based network analysis. The structure lets a student open the relevant experiment and run its implementation independently.”

This is a learning repository, not a network-management product or a real protocol stack.

## 2. Topic groups

| Topic group | Experiments | Main idea |
| --- | --- | --- |
| Network foundations | Network devices | Identify common devices and their roles |
| Framing | Character stuffing, bit stuffing | Mark frame boundaries while handling special data patterns |
| Error detection/correction | Checksum, Hamming code, CRC | Detect or correct transmission errors |
| Reliable transfer | Go-Back-N, Selective Repeat, Stop-and-Wait | Demonstrate acknowledgement, timeout and retransmission behavior |
| Traffic shaping | Leaky Bucket | Control the rate at which packets are released |
| Routing | Dijkstra, Distance Vector, Broadcast Tree | Find paths or construct a distribution tree |
| Network tools | Wireshark, Nmap, NS-2 | Inspect permitted traffic, discover hosts, and simulate network behavior |
| Socket programming | TCP chat and TCP socket examples | Demonstrate client/server communication |

## 3. How to use the repository

1. Open the folder for the experiment you want to study.
2. Choose the Java or Python implementation.
3. Read the comments and identify the input, algorithm state, and output.
4. Run the program using the matching language runtime.
5. Compare the result with the lab's expected behavior.
6. For tool-based experiments, follow the separate tool setup and use only an authorized lab environment.

Python:

```bash
python path/to/program.py
```

Java:

```bash
javac FileName.java
java FileName
```

Java's public class name must match the source filename. Some tool-based experiments require Wireshark/TShark, Nmap, or NS-2 installed separately.

## 4. Important concepts to be able to explain

### Framing

The receiver needs to know where one frame ends and another begins. Character stuffing inserts an escape character when a reserved delimiter appears in the data. Bit stuffing inserts a control bit pattern so data is not mistaken for a frame flag.

### Error detection and correction

- **Checksum:** calculates a value from data words and uses it to detect likely transmission errors.
- **CRC:** treats a bit sequence as a polynomial and uses modulo-2 division to calculate a remainder.
- **Hamming code:** adds parity bits at selected positions and can locate/correct a single-bit error under its assumptions.

### Reliable data transfer

- **Stop-and-Wait:** sends one frame and waits for its acknowledgement.
- **Go-Back-N:** allows a sender window, but after a loss it may retransmit the missing frame and later frames.
- **Selective Repeat:** selectively retransmits missing or damaged frames and buffers correctly received out-of-order frames.

### Routing

- **Dijkstra:** computes shortest paths from a source for non-negative edge weights.
- **Distance Vector:** routers exchange distance information with neighbors and update route estimates.
- **Broadcast tree:** constructs a tree that connects nodes while avoiding cycles; the exact algorithm depends on the implementation.

### Traffic shaping

The Leaky Bucket model releases queued traffic at a controlled rate. When the queue is full, incoming traffic may be dropped. Be able to explain queue size, output rate and overflow behavior.

## 5. Technologies

| Technology/tool | Usage |
| --- | --- |
| Python | Readable implementations of algorithms and simulations |
| Java | Equivalent object-oriented/programming lab implementations |
| Tcl / NS-2 | Network simulation scripts and scenarios |
| Wireshark / TShark | Packet capture and inspection |
| Nmap | Authorized host/network discovery and OS-detection exercises |
| Git / GitHub | Source control and sharing the lab collection |

## 6. Interview and viva questions

**What is the difference between bit stuffing and character stuffing?**  
Bit stuffing operates on bit patterns; character stuffing inserts escape characters into byte/character-oriented data.

**Why does CRC detect burst errors effectively?**  
Its polynomial division properties allow many common error patterns, including many burst errors, to produce a non-zero remainder. The exact detection guarantee depends on the chosen generator polynomial.

**Go-Back-N vs Selective Repeat?**  
Go-Back-N may retransmit multiple frames after a loss; Selective Repeat retransmits only the affected frames and needs receiver buffering/sequence management.

**Why can Dijkstra not handle negative edge weights safely?**  
Its greedy finalisation assumption relies on non-negative edge weights. Negative edges can invalidate that assumption.

**What is the role of an acknowledgement?**  
It tells the sender that the receiver has accepted a frame or data unit, allowing the sender's protocol state to advance.

**What is the purpose of Wireshark?**  
It captures and decodes network packets so a user can inspect protocol headers and traffic behavior.

**What is the difference between a simulation and a real network protocol?**  
A classroom simulation models selected protocol rules; it usually does not reproduce every detail of production networking, congestion, operating-system behavior or hardware.

## 7. Safe use of network tools

Only capture traffic you are permitted to inspect. Use Nmap only against your own computer/network or a target for which you have explicit authorization. Do not scan public or third-party systems without permission. Use the instructor's lab setup for Wireshark and NS-2.

## 8. How to demonstrate an experiment

For any selected lab:
1. State the problem the experiment models.
2. Explain its key input and output.
3. Draw or describe the algorithm state before execution.
4. Run a small example.
5. Explain the output and one edge case.
6. State the algorithm's assumptions and what the simulation does not model.

The repository should be discussed as a set of focused educational implementations. Do not claim that the examples form a complete network stack.
