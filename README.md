# pymannkendall-blood: a port of the Python library pymannkendall in Blood

pymannkendall-blood is an independent port of part of the Python library [pymannkendall](https://github.com/mmhs013/pyMannKendall) 1.4.3 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: testing whether a time series goes up or down. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/science.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`original_test`, `hamed_rao_modification_test` and `sens_slope`

**Limits:** The other tests for seasons, regions and several series are missing. One series at a time and no infinity. Results may differ in the last digits (1e-11). The original already uses NumPy inside its loops.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later, with NumPy. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/pymannkendall-blood.git
cd pymannkendall-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("pymannkendall")
```

## Tests

4 tests in Blood, and 276 cases with the same result as the original. The port refused 3 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Trend test for 365 values | 8.57 | 0.614 | 14 times faster |
| Modified test for 365 values | 9.92 | 0.709 | 14 times faster |
| Slope of 2,000 values | 40.5 | 14.1 | 2.9 times faster |
| Trend test for 8 values | 0.758 | 0.0165 | 46 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can pymannkendall-blood replace the Python library pymannkendall?

Only for the part it covers: `original_test`, `hamed_rao_modification_test` and `sens_slope`. The other tests for seasons, regions and several series are missing. One series at a time and no infinity. Results may differ in the last digits (1e-11). The original already uses NumPy inside its loops. For input it does not cover it stops with an error. You build it yourself, and importing pymannkendall still loads the original.

### Is pymannkendall-blood faster than pymannkendall?

In the main task (Trend test for 365 values) this project measured 8.57 ms for the original and 0.614 ms for the Blood version, which is 14 times faster. No measured task was slower.

### Does pymannkendall-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under MIT, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
