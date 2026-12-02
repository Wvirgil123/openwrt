# morse-fw-wm8108

Board configuration (BCF) files for a WM8108 module built on a Quectel
FGH200M module.

The binaries are supplied by Quectel and are not part of this repository.
Before building the image, copy them into this directory:

```
files/lib/firmware/morse/bcf_default.bin
files/lib/firmware/morse/bcf_boardtype_0205.bin
```

`bcf_default.bin` is used when the chip has no board type programmed in OTP;
`bcf_boardtype_0205.bin` is used when the OTP board id is 0x0205 (the FGH200M
board type).

The package installs the files as `bcf_wm8108_default.bin` and
`bcf_wm8108_0205.bin` and points `bcf_default.bin` / `bcf_boardtype_0205.bin`
at them from `/lib/preinit/81_morse_wm8108_bcf` on every boot.  This keeps
`morse-board-config` as the owner of those paths, so the image does not
conflict with it and other Morse modules are unaffected.
