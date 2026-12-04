---
title: "QEMU/KVM Development Box"
author: ["Thomas Shaw"]
license: "CC BY-SA 4.0"
description: "Get started on a VM that runs its own KVM guests, and use QEMU's control socket to plug a virtual USB keyboard into a guest and type on it."
overview: |
  This VM is a development environment rather than a lab. It can run virtual machines of its own (nested virtualisation), and comes with QEMU, libvirt, Ruby and git, a Debian cloud image for disposable target guests, and two helper commands. It was set up for developing a keystroke injection (BadUSB) simulator: a program that plugs an emulated USB keyboard into a target VM through QEMU's control socket and types on it.

  This sheet shows how to check that the environment works, start a target, and type into the target from a short Ruby script.
tags: ["qemu", "kvm", "qmp", "usb", "hid", "badusb", "ruby", "virtualisation"]
categories: ["projects"]
type: ["lab-sheet"]
difficulty: "advanced"
cybok:
  - ka: "OSV"
    topic: "Role of Operating Systems"
    keywords: ["virtualisation", "hypervisors"]
---

## Introduction {#introduction}

A USB Rubber Ducky looks like a memory stick, but presents itself to the computer as a keyboard and types a prepared script (written in DuckyScript) far faster than a person could. To simulate one without the hardware, a program has to do three things to a target VM: plug a keyboard in, type on it, and unplug it again. QEMU, the emulator that runs each VM, can do all three whilst the VM is running, through the QEMU Machine Protocol (QMP), a control socket that accepts JSON commands such as "add this device" or "press this key".

On a shared lab platform those sockets belong to the hypervisor, and students have no access to it. This VM gives you your own: it runs QEMU with KVM acceleration itself, so each target you start is a VM inside this VM, with a QMP socket in your home directory.

```text
your Ruby code --JSON over qmp.sock--> QEMU running the target
                                          |  usb-kbd plugged into the xhci.0 bus
                                          v
                          target kernel: USB enumeration, HID driver, key presses
```

> Note: The aim is a self-contained command-line tool, in Ruby using only the standard library, that is given its target as a socket path (for example `qmp:unix:/home/developer/targets/t1/qmp.sock`). Connecting it to SecGen, BreakEscape and Hacktivity is done separately, so the tool should not need to know about any of them.

## Getting started {#getting-started}

==VM: On the devbox VM==

==action: Log in as `developer` with the password `tiaspbqe2r`.== This account can use `sudo`, and is in the `kvm` and `libvirt` groups, so it can run VMs without `sudo`.

==action: Check that KVM and QMP hot-plugging work:==

```bash
devbox-check
```

Five lines starting with `OK:` mean everything is working:

```text
OK: /dev/kvm is usable
OK: QEMU is running under KVM
OK: device_add usb-kbd
OK: input-send-event
OK: device_del
```

> Note: `devbox-check` starts a throwaway QEMU with no disk and no operating system, plugs a keyboard into it, sends a key and removes the keyboard. QEMU and QMP need no guest operating system for this; a target only needs one so that something receives the keys. If the first check fails, nested virtualisation is not available on this VM: tell your supervisor rather than trying to fix it.

The VM has 4 CPU cores, 8 GB of memory and about 19 GB of free disk. The following are already installed:

| Purpose | Installed |
|---|---|
| Emulation | `qemu-system-x86_64`, `qemu-img`, libvirt (`virsh`, `virt-install`) |
| Development | Ruby 3.1, git, gcc and make (`build-essential`) |
| Target image | Debian 12 cloud image, `/var/lib/devbox/images/debian-12-generic-amd64.qcow2` |
| Helpers | `devbox-check` and `devbox-new-target` in `/usr/local/bin` (both are short and worth reading) |

> Warning: Keep a copy of your work off this VM. Resetting or rebuilding the VM returns it to the state it was built in, and anything in your home directory is lost.

> Note: The VM may not be able to reach the internet, in which case `apt`, `gem install` and `git push` will fail. Everything above is already installed, and Ruby's standard library (`socket`, `json`, `optparse`) is all the simulator needs. If `git ls-remote https://github.com/cliffe/SecGen.git` fails, ask your supervisor how to move code on and off the VM.

## Starting a target {#starting-a-target}

==action: Start a target called `t1`:==

```bash
devbox-new-target t1
```

The command prints where everything is:

```text
Started t1
  QMP socket: /home/developer/targets/t1/qmp.sock
  USB bus:    xhci.0
  Console:    /home/developer/targets/t1/console.log (the guest takes a minute or so to boot)
  SSH:        ssh -p 2222 debian@localhost (password: xxxxxxxxxxxx)
  Stop:       kill $(cat /home/developer/targets/t1/qemu.pid), then rm -r /home/developer/targets/t1
```

Each target is a Debian 12 VM with 2 cores and 2 GB of memory. Its disk is a copy-on-write overlay on the cloud image, so every target starts clean and changes made in one never reach the image or another target. Each has a USB controller (`xhci`) to plug devices into, its QMP socket, and its serial console logged to `console.log`. The password is generated for each target, and is also in `~/targets/t1/user-data`.

> Note: The first boot can take several minutes (about four in testing), longer than the command suggests. ==action: Watch progress with `tail -f ~/targets/t1/console.log`==, and press Ctrl+C to stop watching.

==action: Once it has booted, log in to the target:==

```bash
ssh -p 2222 debian@localhost
```

The `debian` user can use `sudo` without a password. To run a second target at the same time, give it another name and SSH port, for example `devbox-new-target t2 2223`; with 2 GB each, two or three targets fit. ==action: Stop a target when you have finished with it:==

```bash
kill $(cat ~/targets/t1/qemu.pid)
rm -r ~/targets/t1
```

## Typing into a target over QMP {#typing-over-qmp}

A QMP conversation has a fixed shape. When you connect to the socket, QEMU sends a greeting; you send `qmp_capabilities` to start command mode; after that each command is one JSON object on one line, and QEMU answers each with `{"return": ...}` or `{"error": ...}`. QEMU may also send events (`{"event": ...}`) at any time, which a client should skip whilst waiting for its answer.

Three commands are enough to simulate a BadUSB:

| Command | What it does |
|---|---|
| `device_add` with `driver: usb-kbd`, `bus: xhci.0` and an `id` | Plugs in a USB keyboard; the target finds a new device and loads its HID driver |
| `input-send-event` | Presses or releases one key, named by its QEMU key code (qcode), such as `a`, `shift` or `ret` |
| `device_del` with the same `id` | Unplugs the keyboard |

==action: Save this script as `qmp-type.rb` on the devbox VM:==

```ruby
#!/usr/bin/env ruby
# Plugs a USB keyboard into a target, types a line on it, then unplugs it.
# Usage: ruby qmp-type.rb <path to qmp.sock>
require 'json'
require 'socket'

def qmp(sock, name, args = nil)
  message = { execute: name }
  message[:arguments] = args if args
  sock.puts(message.to_json)
  loop do
    reply = JSON.parse(sock.gets)
    return reply unless reply.key?('event') # skip events QEMU sends on its own
  end
end

def key(sock, qcode, down)
  qmp(sock, 'input-send-event',
      events: [{ type: 'key', data: { down: down, key: { type: 'qcode', data: qcode } } }])
end

sock = UNIXSocket.new(ARGV.fetch(0))
JSON.parse(sock.gets) # QEMU's greeting
qmp(sock, 'qmp_capabilities')
p qmp(sock, 'device_add', driver: 'usb-kbd', bus: 'xhci.0', id: 'ducky')
sleep 2 # give the target's kernel time to find the new keyboard

%w[h e l l o ret].each do |qcode|
  key(sock, qcode, true)
  sleep 0.03
  key(sock, qcode, false)
  sleep 0.03
end

sleep 1
p qmp(sock, 'device_del', id: 'ducky')
```

To see the keys arrive you need two terminals on the devbox VM, such as two SSH sessions or a second console login (Alt+F2). The keyboard types into the target's first text console, `tty1`, where a login prompt normally waits.

==action: In the first terminal, log in to the target and make `tty1` print the next line typed on it:==

```bash
ssh -p 2222 debian@localhost
sudo systemctl stop getty@tty1
sudo stty -F /dev/tty1 sane
sudo head -n1 /dev/tty1
```

==action: In the second terminal, run the script:==

```bash
ruby qmp-type.rb ~/targets/t1/qmp.sock
```

The script prints `{"return"=>{}}` twice, once for the plug and once for the unplug, and the first terminal prints `hello`. ==action: Run `sudo dmesg` in the target== and look at its last lines to see the other side of it: a `New USB device found, idVendor=0627, idProduct=0001` line when the keyboard was plugged in, and `USB disconnect` when it was removed. Rebooting the target brings its login prompt back.

> Question: What would a defender on the target be able to see from those `dmesg` lines, and which of them would differ for a real Rubber Ducky?

## Things to know before building on this {#things-to-know}

The figures below come from reading QEMU's source code, not from measurement, so treat them as predictions; measuring them against a real Rubber Ducky is part of the project's evaluation.

* **Pace the keys.** The emulated keyboard queues at most 16 events and silently drops any more, and the target collects one roughly every 8 to 10 ms. Sending a long payload in one burst loses characters, and the loss looks like a fidelity problem rather than a bug in your code.
* **Wait for the device.** Keys sent before the target has set up the new keyboard join the same queue. Real Ducky payloads start with a `DELAY` for the same reason; how long each operating system needs is worth measuring.
* **Keys, not characters.** A qcode is a physical key, and the target's own keyboard layout decides which character it produces. Capitals need `shift` held down, and symbols such as `@` and `"` sit on different keys on UK and US keyboards, so a DuckyScript compiler needs a layout table.
* **It always looks like a QEMU keyboard.** `usb-kbd` reports vendor `0627`, product `0001` and the name "QEMU USB Keyboard"; only its serial number can be changed (a `serial` argument to `device_add`). A target that checks vendor IDs can tell it from a Rubber Ducky.
* **Release what you press.** Whilst the keyboard is plugged in, it receives every key event QEMU handles for that target. Release any held keys and unplug the keyboard before your program exits, including when it is interrupted, or a stuck Shift or Ctrl affects whoever uses the target next.
* **QMP has no password.** Anyone who can open a QMP socket controls that VM completely. Keep the sockets as Unix sockets in your home directory rather than switching them to TCP.

> Note: There is no Windows target image on this VM. QMP works the same way whatever the guest runs, but testing against Windows needs a separate arrangement with your supervisor.

## Where next {#where-next}

At this point you have:

* checked that KVM and QMP hot-plugging work on the devbox VM;
* started a disposable Debian target and logged in to it;
* plugged a USB keyboard into the target, typed a line on it and unplugged it, from Ruby, and seen each step from inside the target.

> Tip: Well done! The script above already contains the injector's three operations; your project plan sets out what to build around them, starting with a DuckyScript compiler that can be tested without any VM.
