# Python and C practice programs

![Python 3](https://img.shields.io/badge/Python-3-blue)
![C](https://img.shields.io/badge/language-C-blue)
[![MIT license](https://img.shields.io/badge/license-MIT-green)](LICENSE)

Practice reading three integers and combining conditions with `and` in Python
and `&&` in C. Each program asks for one integer at a time. Press Enter after
each value.

## Contents

- [Student marks](#student-marks)
- [Triangle angles](#triangle-angles)
- [License](#license)

Run the commands below from the repository folder in a Linux or macOS terminal.
The Python programs use Python 3 with no extra packages. The C example requires
a C compiler such as GCC or Clang.

## Student marks

[pass|fail.py](pass%7Cfail.py) prints `Pass` when **each** of the three marks
is at least 35. For example, `35, 35, 35` passes but `100, 100, 34` fails.

```sh
python3 'pass|fail.py'
```

[updatepass|fail.py](updatepass%7Cfail.py) currently contains the same code.
You can run either file. Keep the quotes so the shell treats the vertical bar
as part of the filename.

```sh
python3 'updatepass|fail.py'
```

## Triangle angles

[validangle.py](validangle.py) and [updatevalid.c](updatevalid.c) implement
the same check. All three angles must be positive and add up to 180 degrees.
Try `90, 60, 30` in both programs, then try `0, 90, 90` to see why the sum
alone is insufficient.

Run the Python version directly.

```sh
python3 validangle.py
```

Compile the C version once, then run the resulting executable.

```sh
cc updatevalid.c -o triangle
./triangle
```

## License

These examples use the [MIT License](LICENSE).
