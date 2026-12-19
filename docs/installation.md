# Install TabOS or try the simulator

Open [TabOS Releases](https://github.com/zoul0813/tab5-tabos/releases) and expand
**Assets** on the newest pre-release. Download **two files from that release**.

1. **`tabos-tfcard.tar.gz`** is required for every installation. It contains
   the shell, applications, examples and licenses. Download it once if you're
   trying multiple devices.
2. Pick your platform below and download its package too.

| Platform | Second download | Where the TF card files go |
| --- | --- | --- |
| [Apple Silicon Mac](#macos) | `tabos-macos-arm64.tar.gz` | `tabos-macos-arm64/rootfs/T/` |
| [Linux x86-64](#linux) | `tabos-linux-x64.tar.gz` | `tabos-linux-x64/rootfs/T/` |
| [M5Stack Tab5](#install-on-a-tab5) | `tabos-tab5-release.tar.gz` | Top level of the physical microSD card |

Skip GitHub's **Source code** downloads unless you want to
[build from source](../README.md#build-from-source). These instructions assume
both archives are in `~/Downloads`. Use a fresh folder for each pre-release
and back up personal files before updating.

## Try the simulator

The simulator uses a folder as its TF card. No physical card is needed.
If your browser already extracted the downloads, create `rootfs/T/` beside
`run.sh` and copy `bin/`, `data/` and `share/` into `T/`. Then open a terminal
in the simulator folder and run `./run.sh`.

The simulator runs the same apps as the Tab5, but
some hardware features are unavailable. There are no native Windows, Intel Mac,
or Linux ARM simulator packages.

### macOS

In Terminal, extract both archives and start the simulator.

```sh
cd ~/Downloads
tar -xzf tabos-macos-arm64.tar.gz
cd tabos-macos-arm64
mkdir -p rootfs/T
tar -C rootfs/T -xzf ../tabos-tfcard.tar.gz
./run.sh
```

The launcher removes the macOS quarantine attribute from the extracted package.
Only run it on a download you trust. The app is ad hoc signed.

### Linux

CI builds and tests the package on Ubuntu 26.04. In a terminal, run these commands.

```sh
cd ~/Downloads
tar -xzf tabos-linux-x64.tar.gz
cd tabos-linux-x64
mkdir -p rootfs/T
tar -C rootfs/T -xzf ../tabos-tfcard.tar.gz
./run.sh
```

On either system, keep the extracted folder together in a writable location.
Verify that `rootfs/T/bin/shell` exists. The launcher maps `rootfs/T/` to `T:/`.
[Check that the shell starts](#check-your-installation).

## Install on a Tab5

You'll need an M5Stack Tab5, its keyboard, a TF (microSD) card, a card reader
and a USB-C **data** cable. The steps below use a macOS or Linux terminal.
**Flashing replaces the firmware on the Tab5.** Save any existing data and
make sure you have a way to restore your previous firmware before proceeding.

Extract the firmware and TF card files into separate folders.
Keep this terminal open for flashing.

```sh
cd ~/Downloads
mkdir tabos-install
cd tabos-install
mkdir tfcard firmware
tar -C tfcard -xzf ../tabos-tfcard.tar.gz
tar -C firmware -xzf ../tabos-tab5-release.tar.gz
cd firmware
```

### Prepare the TF card

1. Put the card in your computer's reader. Use a FAT32 card. If you need to
   format it, back it up first. Formatting erases the card.
2. Open `Downloads/tabos-install/tfcard/` in your file manager. Copy
   **`bin/`, `data/` and `share/`** directly to the top level of the card.
   Leave the `firmware/` folder and the compressed archives on your computer.
3. Check the card layout below. In particular, `bin/shell` must be directly
   under the card root. A path like `tfcard/bin/shell` will prevent startup.
4. Safely eject the card, insert it into the powered-off Tab5 and attach the keyboard.

```text
TF card
├── bin/
│   ├── shell
│   ├── pool
│   └── …other applications
├── data/
│   ├── basic/
│   └── lua/
└── share/
    └── licenses/
```

The card becomes `T:/`. TabOS loads its command shell from `T:/bin/shell`
on every boot. Keep the card inserted while the system is running.

### Flash the firmware

1. Connect the **Tab5 USB-C** programming port to your computer. Close any
   serial monitor. Turn on the Tab5.
2. Install [Espressif esptool](https://docs.espressif.com/projects/esptool/en/latest/esp32p4/installation.html)
   if needed. These commands use Python 3 and an isolated environment in
   the extracted folder.

   ```sh
   python3 -m venv .venv
   . .venv/bin/activate
   python -m pip install 'esptool>=5,<6'
   ```

3. Find the serial port that appears when you connect the device. Use the command
   for your computer and compare the results with the Tab5 unplugged if needed.

   ```sh
   ls /dev/cu.usbmodem*  # macOS
   ls /dev/ttyACM*       # Linux
   ```

4. In the directory containing `flash_args`, replace the example port with
   your own (for example, `/dev/ttyACM0` on Linux). Confirm it belongs to the
   Tab5 before writing.

   ```sh
   esptool --chip esp32p4 --port /dev/cu.usbmodem101 --baud 460800 write-flash @flash_args
   ```

   Keep the `@` in the command. The file supplies the offsets and filenames
   for the bootloader, partition table and TabOS. esptool 5 may warn about deprecated
   option names such as `--flash_mode` in this file. It still accepts them.
   Keep the device connected until esptool finishes verifying the writes.

5. The Tab5 should restart. If needed, reset it with **Del** released.

## Check your installation

Look for `TabOS shell` followed by a prompt such as `T:/>`. Enter `help`
to list commands, then `ls T:/bin` to see installed apps. Try `pool` to open
the [8-ball game](pool.md). Press **Q** to quit.

![Pool welcome screen after launching the bundled game](images/pool-stage8-title.png)

## Update TabOS

Download the TF card archive and platform package from the **same pre-release**. The application interface
can change between builds.

- **Simulator** — repeat both extraction steps in a fresh folder. Copy your personal files from
  the old `rootfs/T/` as needed. Keep the new binaries and libraries.
- **Tab5** — back up the card, repeat the card and flash steps, and replace
  the bundled files. Preserve personal files such as those under `user/`.
  A card reader works even when the old firmware cannot start the shell.
- **Optional USB storage mode** — with TabOS already installed, hold the Tab5
  Keyboard **Del** key while resetting until the storage screen appears.
  Connect **Tab5 USB-A** to **computer USB-C** with a data cable. Copy the
  files as above and safely eject the disk to restart. The programming
  USB-C port cannot expose the card. See [USB storage details](filesystem.md#boot-usb-storage-mode).
  Developers on macOS can use `./apps/build.sh --msc` with the card mounted
  at `/Volumes/TAB5` to build, copy and eject.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| No `run.sh` | Check the download name and open the extracted simulator folder. GitHub source archives need a build. |
| Shell missing on either platform | Extract `tabos-tfcard.tar.gz` as well as the platform download. Check for an extra folder between `T:/` and `bin/`. |
| Simulator exits immediately | Run `./run.sh` in a terminal to see the error. Check the CPU architecture and check for `rootfs/T/bin/shell` beside the launcher. For Linux library version errors, try Ubuntu 26.04. |
| No serial port | Use a data cable on Tab5 USB-C. Check power and try a direct computer port. On Linux, check your user's serial device permissions. |
| esptool cannot connect | Confirm the port, close other serial tools and retry at `--baud 115200`. |
| Missing `flash_args` or a binary | Run the flash command from the extracted folder with `flash_args`, `TabOS.bin`, `bootloader/` and `partition_table/` together. |
| Boot stops before the shell | Check the boot report for `T:/`. Check FAT32, card seating, `bin/shell` and matching firmware and app versions. |
| Tab5 stays in USB storage mode | Safely eject the card on the computer, disconnect USB-A and reset without holding **Del**. |
