# UART-IP-Core 🌐

## Project Overview

The **UART-IP-Core** project provides a complete **Universal Asynchronous Receiver/Transmitter (UART) Intellectual Property (IP)** design. Developed using **Verilog HDL**, this core is specifically targeted for seamless integration into **virtual System-on-Chip (SoC) environments** utilizing **Intel Quartus Prime** and the **Qsys/Platform Designer** toolchain.

This IP enables standard serial communication, allowing the virtual SoC to exchange data with external environments (e.g., PC, peripherals) via serial protocols.

## Key Features

* **Full-duplex** Asynchronous Serial Communication.
* Includes **Baud Rate Generator** for flexible speed configuration.
* **Avalon Memory-Mapped (AV-MM)** interface for easy connection to the Qsys system fabric.
* Integrated **Hamming Decoder** logic, suggesting built-in error detection and correction capabilities.
* Separate Transmitter (`uart_tx.v`) and Receiver (`uart_rx.v`) modules for clarity.

## Project Structure & Core Files

The project includes all necessary Verilog modules and Quartus/Qsys specific files:

| File Name | Description |
| :--- | :--- |
| `uart.v` / `uart_avalon.v` | Top-level module and Avalon-wrapped interface for Qsys. |
| `baud_rate_generator.v` | Generates the precise clock signals for the required **baud rate**. |
| `uart_tx.v` | The **Transmitter** logic (parallel-to-serial conversion). |
| `uart_rx.v` | The **Receiver** logic (serial-to-parallel conversion). |
| `controller.v` | The main Control Logic for managing UART operations. |
| `hamming_decoder.v` | Module for basic **error correction (Hamming code)**. |
| `custom_uart_hw.tcl` | **Qsys Component Tcl script** for defining the IP's parameters and ports in Platform Designer. |
| `*_testbench.v`, `*.vwf` | Files for **Simulation** and waveform verification. |
| `*.qpf`, `*.qsf` | Intel Quartus Prime Project and Settings Files. |


## Technology Stack

* **Hardware Description Language:** Verilog HDL
* **Target Tool:** Intel Quartus Prime
* **System Integration:** Qsys / Platform Designer (Utilizing the **Avalon** bus specification)
* **Simulation:** ModelSim / Quartus Native Simulation Tools

## Quick Start (Qsys Integration)

1.  **Open Quartus Project:** Load the main Quartus Prime project.
2.  **Add IP to Qsys:** Place the project files, especially the Verilog files and `custom_uart_hw.tcl`, in an accessible directory for Platform Designer (Qsys).
3.  **Instantiate in Qsys:** Open Qsys and search for the custom UART IP (defined by the Tcl script).
4.  **Connect Interfaces:**
    * Connect the **Avalon Memory-Mapped Slave** port to an appropriate Master (e.g., Nios II CPU Data Master).
    * Connect the external serial signals (`rx`, `tx`) to external I/O ports.
    * Connect clock and reset signals.
5.  **Generate System:** Generate the Qsys system (Generate HDL).
6.  **Compile & Deploy:** Compile the entire Quartus project and download it to the target FPGA device.
