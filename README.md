![](../../workflows/gds/badge.svg) ![](../../workflows/docs/badge.svg) ![](../../workflows/test/badge.svg) ![](../../workflows/fpga/badge.svg)

# FIR Filter with UART output

A selectable 8-bit FIR (Finite Impulse Response) filter written in Verilog for [Tiny Tapeout](https://tinytapeout.com). It includes four filter types and sends the filtered signal over UART.

- [Project documentation](docs/info.md)

## How it works

The design takes a digital audio signal on `ui_in`, filters it and sends the result through `uart_tx.v`. It samples the input at 8 kHz, which gives a bandwidth of 4 kHz.

The filter uses fixed-point arithmetic, with 11 coefficients in Q1.7 format. To save area, a single multiplier and accumulator is reused for all the coefficients. The output is truncated and saturated to 8 bits.

The filter type is selected with two pins:

| `uio[2]` | `uio[1]` | Filter | Response |
|:---:|:---:|---|---|
| 0 | 0 | High pass | Stops 0 to 1000 Hz, passes 1500 to 4000 Hz |
| 0 | 1 | Low pass | Passes 0 to 1000 Hz, stops 1500 to 4000 Hz |
| 1 | 0 | Band pass | Passes 2000 to 3200 Hz, with the peak near 2.6 kHz |
| 1 | 1 | All pass | Passes the full band with a gain close to 1 |

The all-pass option uses a single coefficient.

![Frequency response of the four filters](docs/filter_frequency_response.png)

## Pinout

| Pin | Direction | Function |
|---|---|---|
| `ui[7:0]` | Input | Input sample, signed 8-bit (two's complement) |
| `uo[7:0]` | Output | Filtered sample, signed 8-bit |
| `uio[0]` | Output | UART TX |
| `uio[2:1]` | Input | Filter selection |

## How to test

1. Provide a 25 MHz clock and reset the design with `rst_n` low.
2. Select a filter with `uio[2:1]`.
3. Apply the 8-bit input signal to `ui[7:0]`. The design takes one sample every 125 µs.
4. Read the filtered signal from `uio[0]` over UART (115200 baud, 8 data bits, no parity, 1 stop bit), or directly from `uo[7:0]`.

To run the simulation, with Icarus Verilog installed:

```sh
cd test
pip install -r requirements.txt
make -B
```

## External hardware

The filter needs no additional components. To read the UART output on a computer, use a USB to serial adapter.

## Source files

| File | Description |
|---|---|
| [`tt_um_bruniliomuy_top.v`](src/tt_um_bruniliomuy_top.v) | Top module, sample rate and baud rate timing |
| [`filtro_fir.v`](src/filtro_fir.v) | FIR filter and coefficients |
| [`SatTruncFP.v`](src/SatTruncFP.v) | Fixed-point truncation and saturation |
| [`uart_tx.v`](src/uart_tx.v) | UART transmitter |

## About Tiny Tapeout

Tiny Tapeout is an educational project that makes it easier and cheaper to get digital and analog designs manufactured on a real chip. More information at [tinytapeout.com](https://tinytapeout.com).

## Author

Bruno Moreira ([@BruniliomUY](https://github.com/BruniliomUY))

## License

See [LICENSE](LICENSE).
