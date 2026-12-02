This guide takes you from the first launch of Luscus to your first profile applied: one device, its controls recognised, its LEDs following them.

## How Luscus sees your hardware

Four words, each a step of this guide:

- **A device** is what you hold: a grip, a throttle, a panel. Luscus knows it by the name you give it, with each of its controls — buttons, switches, selectors, axes… You can have several devices of the same model, each with its own name: two Alpha Prime grips for a HOSAS setup, "Left stick" and "Right stick".
- **Its inputs** are what Windows receives from it, numbered by its firmware: a Virpil device can expose more than a hundred buttons, where you hold a hat, a selector, a two-stage trigger. Luscus lets you work with the controls you hold, not with numbers: it has to learn which input is which control — that is the **assignment**, done once.
- **A layout** gives the LEDs of a device their colours, by rules that read your controls.
- **A profile** — one per aircraft, say — chooses a layout for each device and applies them all at once.

## 1. First launch

Download `luscus.exe` from the [latest release](https://github.com/LookForward-IT/luscus/releases/latest), scan it with your antivirus, and run it. Read and accept the terms of use.

The tabs are on the left; this guide goes through **Devices**, **Layout** and **Profile**. Plug in your hardware before going on.

**Luscus does not find your devices?** If you use HidHide, add `luscus.exe` to its list of applications: until then, your devices do not appear in Luscus at all — or, once declared, they show as not connected. HidHide knows a program by where its file is: if you move the file, or run a new version from elsewhere, add it again.

## 2. Add a device

![The New device window: the MongoosT-50CM3 chosen, its controls proposed and renamed, its drawing beside](https://github.com/user-attachments/assets/93856a64-1799-4eec-b02a-75081d974cb7)

In the **Devices** tab, choose **Add Device**. The **New device** window opens:

1. Give the device a name — the one you will see everywhere in Luscus.
2. Choose **A model Luscus knows** and pick yours: Luscus proposes all its controls at once, and for the Alpha Prime and the MongoosT-50CM3 a drawing shows where each one is. If your device is not among the models, choose **Describe it yourself** and say how many controls of each type it has.
3. Look over the proposal — you can rename a control, or change a setting — then choose **Create**.

Then say where the device is plugged in, under **Connected to**: Luscus reads it from there. A device plugged into the `AUX` port of another one is that device's secondary. Save.

**Name the controls your way.** Each control can be renamed to your liking, in the proposal or later in the device's **Controls**. A name belongs to the device, not to a profile: it is the same in every profile, so choose names that suit all your aircraft — or neutral ones. In the pictures of this guide, the controls bear names from the A-10C, by taste: a choice made for the aircraft flown most.

## 3. Assign its inputs

![The guided assignment: Air Brake North waiting for its gesture, the input that answered proposed, the drawing beside](https://github.com/user-attachments/assets/9b8505d4-3f50-43d4-aace-2a77aaa3a8c6)

Choose **Assign inputs…** on the device. Luscus leads you control by control:

1. **Hands off the hardware** for a moment: Luscus sets apart the inputs that move on their own.
2. For each control, do what Luscus asks — press the button, move the axis, turn the selector. It shows what it sees and proposes the input that answered. A control made of several parts comes back once per part: each direction of a hat, each stage of a two-stage trigger, the press of a ministick.
3. **Confirm** (Enter) if it is right, **Again** (A) to redo the gesture, **Skip** (S) to leave the control for later.

Nothing is assigned without your confirmation. When every step is done, save the device.

*For advanced uses:* the **System** tab lists every input of your hardware and lets you assign from the input side. It is not needed to get started: the guided assignment above is the way to go.

## 4. Make a layout

![The Layout tab: the throttle's layout, a layer over the base while Air Brake is North or South, LED B6 and its rules, each direction with its colour](https://github.com/user-attachments/assets/840dc919-52de-418b-a965-e13f45f682fe)


In the **Layout** tab, choose **Add Layout**, give it a name, and choose its **Device**. The LEDs of the device are listed, each with its rules:

- Choose a LED, then **+ Rule**: pick a control, and give a colour to each of its states — Released and Pressed for a button, each position for a selector. A colour is set by its red, green and blue, each from off to full; the swatch beside shows the result. You set the LED directly: what you choose is what it shows.
- The rules of a LED are read in order; the first that applies gives the colour. The last one, **Default**, applies when no other does.
- **+ Layer** adds a layer over the base: it takes over while its condition holds — a switch on, a selector on a given position.
- **Preview** makes your real LEDs show the layout while you edit it.

Save the layout.

## 5. Make a profile and apply it

![The Profile tab: the DCS A-10C profile applied, its three expected devices, each with its LED layout](https://github.com/user-attachments/assets/68c5b8f7-e3ac-4eb8-b181-ab23dc47bb01)

In the **Profile** tab, choose **Add Profile** and give it a name. Under **Expected devices**, tick the devices this profile uses and choose the **LED layout** of each. A profile knows the devices it expects: if one of them is not plugged in, it tells you. Save.

Then apply it with **▶** on its card: your LEDs now follow your controls, until you apply another profile. Leave Luscus open while you play: it is Luscus that lights them. It is built to be light, so as not to get in the way of the game.

## When something changes

- **A device moved to another USB port, or a firmware update:** its inputs may have moved. Choose **Clear assignment** on the device first, then **Assign inputs…** again; your layouts and profiles stay as they are.
- **A problem, a question?** Use "Report a problem" in the About tab, or open an [issue](https://github.com/LookForward-IT/luscus/issues/new/choose).
