# Resistor color code decoder

A Python and Streamlit calculator for reading 3-, 4- and 5-band resistors. Select the colors in order to see the nominal resistance and the range allowed by the tolerance band.

[Open the calculator](https://resistor-color-code-decoder.streamlit.app) · [View the Python source](RCCD.py)

## Try a 4-band resistor

| First digit | Second digit | Multiplier | Tolerance |
| --- | --- | --- | --- |
| Yellow (4) | Violet (7) | Red (×100) | Gold (±5%) |

The first two bands give 47. Multiplying by 100 gives **4.7 kΩ**. With a 5% tolerance, the expected range is **4.465–4.935 kΩ**.

For a 5-band resistor, read three significant digits before applying the multiplier. A 3-band resistor has no separate tolerance band.

## Run locally

From the repository folder with Python installed, run

```sh
python -m pip install streamlit
python -m streamlit run RCCD.py
```

Open the local URL printed by Streamlit. Use the reset button to start another measurement.
