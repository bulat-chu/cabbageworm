## The Display

The first thing to take care of is the display. Without a suitable display, this project loses much of its appeal. For me, the low resolution of the original display is almost as big of an issue as the performance of the ancient CPU.

After digging around on Panelook, I found a display that matches the original dimensions perfectly. These are 12.1" 1920×1200 panels used in various Panasonic laptop models.

There are two types, but for some reason, I can only find one of them for sale: CLAA121FP01. The G121UAN01.0, on the other hand, seems to be some kind of exotic rarity.

Moving the touchscreen over shouldn't be difficult, right? Just peel it off and stick it onto the new display. Easy, right?

<img width="500" height="432" alt="image" src="https://github.com/user-attachments/assets/a5e44d6d-7049-46bf-834f-2680132cfea4" />

As for the connection, I had already worked on the X60T project and [connected](https://github.com/bulat-chu/WACOM-ThinkPad-Digitizer/blob/main/SU-1208E-01X.md) its touchscreen to USB using an ESP32-S3 SuperMini. The setup here is basically the same.

<img width="540" src="https://github.com/user-attachments/assets/85a62d07-b1c6-4f65-aab6-781372e2b21d" />

"But will it actually work?" I was worried about that too. Fortunately, everything worked out. The back of the display isn't covered with foil, just a mirrored plastic film, so the touchscreen can still detect the stylus correctly.

However, there are a couple of catches:

- You need to carefully peel off the LCD control board and slide the touchscreen's EMR sensor underneath it.
- Everything works correctly, but there are a few areas with poor sensitivity. They're close to the edges of the display, around the metal frame of the panel. Unfortunately, there's not much you can do about that.

"Does the display even work with Framework?" I tested it using a 40-pin to 30-pin adapter, and it worked without any problems.

<img width="540" src="https://github.com/user-attachments/assets/dac21135-027c-4feb-8e00-caff54802a2a" />

<img width="540" src="https://github.com/user-attachments/assets/9d1f50cf-3260-4e4b-a569-e75795172dee" />

So, the electrical compatibility of both the display and touchscreen is sorted out. But to keep everything in place instead of letting it wobble around, I still had to do a bit of tinkering and make a spacer between the display and the rear cover (`spacer.stp`). I also put some foam underneath it.

<img width="540" src="https://github.com/user-attachments/assets/5ae363c3-53ea-4350-bb14-2b86ad0bd3d2" />

<img width="540" src="https://github.com/user-attachments/assets/835d38de-026b-46a9-a903-f6586baa4993" />

---

A couple of months later, let's move on to installing the camera and its cable.

<img width="540" src="https://github.com/user-attachments/assets/7c0ca7d7-328f-4c0f-8214-4504c6ef19e8" />

To install the camera, you need to 3D-print two or three mounting posts and glue them in place. Make sure to align them with the camera opening in the B-Shell first.

<img width="540" src="https://github.com/user-attachments/assets/9af30257-36f5-4fad-b2f7-927546bf4cfa" />

Once that's done, install the camera, check its position, and mark where the cable needs to go. Then file down that area so the cable can fit through.

<img width="540" src="https://github.com/user-attachments/assets/a36d7eed-3a52-42fe-8a11-f70d439f6809" />

<img width="540" src="https://github.com/user-attachments/assets/624a5d7c-7477-42dc-9394-951ac1022442" />

You may have noticed that the display panel is centered using rubber spacers.

---

## B-Shell

Let's move on to the B-Shell.

Install the fingerprint reader and the 3.3 V voltage regulator.

Figure out where the microphones from the Framework camera should go and drill the necessary holes. Instead of the original transparent windows for the ambient light sensor and status indicator, I used a small piece of transparent filament.

For the laptop lid sensor, you'll need to glue a magnet in place. **The distance from the very top edge of the B-Shell is 119 mm. The polarity doesn't matter.**

<img width="540" src="https://github.com/user-attachments/assets/79183e67-a070-4569-84c2-75713c4fd6f0" />

A later version of the fingerprint reader wiring.

<img width="540" src="https://github.com/user-attachments/assets/9d1e6fcf-ed11-4e64-b54c-d2733482c75a" />

Now connect the cables, route them into place, and close everything up.

<img width="540" src="https://github.com/user-attachments/assets/9b760d5b-bc5a-48b8-a5b5-64fd3fa73866" />

<img width="540" src="https://github.com/user-attachments/assets/0fa5ff41-9e15-4879-beaf-6b026bce7ef0" />

---

Instructions for connecting the status indicator panel can be found here: [zmk-X201T-statusbar](https://github.com/bulat-chu/zmk-X201T-statusbar).

It's implemented as a ZMK module and connected through the keyboard adapter, which also handles events and communication with the OS. The status panel's own firmware has been modified.

<img width="540" src="https://github.com/user-attachments/assets/c6c1a05e-2b67-4d02-835e-f9037ec8893e" />

*To be continued... maybe. maybe not. maybe...*

<img width="540" src="https://github.com/user-attachments/assets/5da26d0f-5502-4c25-9bac-30b41dff6d2d" />
