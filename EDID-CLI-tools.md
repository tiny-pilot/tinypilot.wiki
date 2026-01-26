Displays share their capabilities with other devices with a message called an [EDID](https://en.wikipedia.org/wiki/Extended_Display_Identification_Data). The EDID contains the display's manufacturer name, product name, and other metadata.

You can use some helpful CLI tools to dump and decode the current connected display's EDID on Linux-based systems. However, these tools don't allow you to *edit* the EDID. If you need to edit an EDID, you can use [AW EDID Editor](https://analogway.com/americas/products/software-tools/aw-edid-editor). You can install AW EDID Editor on Linux-based systems [using Wine](https://github.com/tiny-pilot/tinypilot/wiki/Running-AW-EDID-Editor-using-Wine).

## Install the packages

Install the `read-edid` and `edid-decode` packages using `apt`:

```bash
sudo apt install read-edid edid-decode -y
```

## Usage examples

### Dumping the current display's EDID

Grab the EDID and hex dump it to `stdout`:

```bash
sudo get-edid --quiet | hexdump -e '16/1 "%02x" "\n"'
```

Grab the EDID and dump it as a binary file:

```bash
sudo get-edid --quiet > current-edid.bin
```

### Decoding an EDID

Grab the EDID and decode the information into human-readable text:

```bash
sudo get-edid --quiet | edid-decode
```

Decode an EDID from a binary file:

```bash
edid-decode < edid.bin
```
