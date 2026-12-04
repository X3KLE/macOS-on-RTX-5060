# macOS on an RTX 5060

macOS Tahoe running inside Windows 11, with an NVIDIA RTX 5060 drawing the desktop. Apple has never supported this card.

**Made by [X3KLE](https://github.com/X3KLE)**

![The macOS Tahoe desktop running at 2560×1440 on a Windows PC](images/macos-clean-desktop.png)

## What it does

- Runs macOS Tahoe 26.7.3 in a window on a normal Windows 11 gaming PC.
- Uses the RTX 5060 to draw the whole desktop at 2560×1440.
- Runs real Mac apps, including the App Store, Safari and Xcode.
- Has built a sample iPhone app in Xcode, in 31 seconds.

![macOS with Terminal, Safari and the App Store open](images/macos-desktop-apps.png)

## How it fits together

```mermaid
flowchart LR
  A["macOS<br/>thinks it has an Apple GPU"] --> B["QEMU<br/>virtual Mac on Windows"]
  B --> C["Graphics library<br/>Apple's Metal to Vulkan"]
  C --> D["NVIDIA driver<br/>RTX 5060"]
  D --> E["A window on Windows"]
```

macOS talks to a virtual graphics card. An open-source library turns those commands into Vulkan, which the RTX 5060 understands. The finished picture appears in a normal window.

## Getting it to work

| 1. Get Apple's kernel to boot | 2. Reach the installer | 3. Install it |
|---|---|---|
| ![macOS startup log text](images/boot-log.png) | ![The macOS Tahoe installer](images/installer-start.png) | ![The installer with 12 minutes left](images/installer-progress.png) |

### The crash before the screen turned on

macOS died so early in startup that it couldn't show an error. I dumped the virtual machine's memory, found the crash message in it, and worked back from there.

Windows and QEMU were giving macOS two different answers about the processor: one said 8 CPUs, the other said 1. macOS divided one by the other, rounded down to zero, then divided by zero. Making QEMU answer both questions fixed it.

### Teaching a Linux library to run on Windows

The graphics library only ran on Linux and Mac, and it relies on memory tricks Windows does differently.

I added a layer of about 1,700 lines of Rust that recreates those Linux features on Windows. It maps the same memory in several places at once and fills in pages only when they're first touched. With that in place, about 6,700 lines of the library's Linux code build on Windows with their logic intact.

### Finding out why it was slow

Dragging a window ran at about 30 fps. I measured each step and ruled out the mouse, the timers and the display. The real problem was the link to the graphics card: the library couldn't tell which parts of an image had changed, so it kept sending all of it.

I added tracking for the surfaces that only the graphics side ever writes to.

| Dragging a Terminal window | Before | After |
|---|---|---|
| Data sent to the card | 20–34 GB/s | 8 GB/s |
| Graphics card load | about 96% | 33% |
| Frame rate | about 30 fps | 32.7 fps |

The card now has plenty of room to spare, but the frame rate barely moved. So the remaining delay is in how macOS and Windows take turns on each frame.

## Where it stands

It works, and it isn't finished.

- macOS sees a 2560×1440, 240 Hz display, but dragging windows still runs at about 30 fps. Closing that gap is the next job.

  ![macOS reporting 2560 x 1440 at 240 Hz](images/display-mode.png)
- Plugging an iPhone straight into the virtual Mac doesn't work. I traced it to the Windows USB drivers, which can't switch the phone into the mode Xcode needs. The plan is to build the app in macOS and install it from Windows. That works up to the signing step.

## Built with

Windows Hypervisor Platform, QEMU, Vulkan, SDL3, Rust and C, on an Intel i7-14700KF with an RTX 5060.

This stands on other people's open-source work: [QEMU](https://www.qemu.org), OpenCore, and steelbrain's [reims-vgpu](https://github.com/steelbrain/reims-vgpu) and [metal2vulkan](https://github.com/steelbrain/metal2vulkan). Those projects do the heavy lifting. This project adds the Windows port and the fixes above. It isn't connected to Apple or NVIDIA.

---

Made by [X3KLE](https://github.com/X3KLE), with help from AI coding tools including Claude. The code is private; this page is a showcase. See [all my projects](https://github.com/X3KLE/X3KLE).
