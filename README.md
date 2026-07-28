# Kylin Disk Hider

A small terminal utility for Kylin Linux. It hides selected disk partitions from udisks2-aware desktop tools by writing udev rules.

## Run On Kylin

Copy this folder to the Kylin machine, open a terminal in the folder, then run:

```bash
sudo python3 main.py
```

The tool lists partitions in the terminal. Type numbers to add them to the hidden list, for example:

```text
1 3
```

Running the tool again and typing `2` keeps the already hidden partitions and adds partition 2. To unhide partitions, type `u 2 3`. To clear all hidden partitions, type `n`.

## Double-click Helper

If you want a batch-file-like launcher, try this once after copying the folder to the Kylin machine:

```bash
chmod +x run_admin.sh
./run_admin.sh
```

After that, you can try double-clicking `run_admin.sh`. It attempts to open a terminal and run:

```bash
sudo python3 main.py
```

If double-clicking does nothing, right-click the folder, choose "Open in Terminal", then run `sudo python3 main.py`.

## How It Works

The tool reads partitions from:

```bash
lsblk -J -o NAME,PATH,FSTYPE,SIZE,UUID,LABEL,MOUNTPOINT,TYPE
```

When you apply the selection, it writes:

```text
/etc/udev/rules.d/99-kylin-disk-hider.rules
```

Each hidden partition is represented as:

```text
ENV{ID_FS_UUID}=="<partition-uuid>", ENV{UDISKS_IGNORE}="1", ENV{UDISKS_PRESENTATION_HIDE}="1"
```

After writing rules, the tool reloads udev and tries to unmount selected non-critical partitions so the file manager stops showing stale mounted entries.

## Notes

- This only hides partitions from desktop/udisks2 presentation.
- It does not delete, format, encrypt, or alter partition data.
- The rule is matched by filesystem UUID, so reformatting a partition requires selecting it again.
