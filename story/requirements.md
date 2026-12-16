## What about the initial requirements?

1. **Preserve the original features.**

   Older laptops are generally quite different from modern ones. One of the main differences is the large number of ports and status indicators. The Tablet series, in turn, has its own distinctive features: a touchscreen and the ability to convert the laptop into a tablet.

2. **Preserve the brutal look of a black brick with a red dot in the middle of the keyboard.**

3. **Ensure at least some ability for future upgrades.**


---

I immediately ruled out designing my own motherboard because it would be too expensive for a one-person project and would require dealing with the complexity of modern high-frequency electronics.


Mini PC boards and various Raspberry Pi, Orange Pi, and similar platforms are also out. One of the main reasons is that they may have limitations or differences that would make them unsuitable for my future "daily driver".

At the moment, I see two main candidates: MNT Reform and Framework.

Both projects are relatively open and fairly recent. However, Framework has a larger user base and a more established ecosystem. This is important for a device with a long expected lifespan. These factors give me some hope that replacement parts will remain available and that the platform will continue to receive support, at least from the community.

Based on this, it makes sense to maintain at least some compatibility with these platforms, especially when it comes to critical components.

---

This gives us a much clearer list of requirements:

1. **Original parts:** case, touchscreen, status indicators.

2. **New parts:** (Framework) motherboard, expansion cards, camera, battery, audio card; (non-Framework) speakers and display panel.

3. **Compatibility layer between the old and new parts:**
   - **Electronics:** keyboard adapter, touchpad adapter, touchscreen adapter, adapter for the status indicators and display buttons.
   - **Physical connections:** cables for the display and speakers.

---

Now that the component requirements are clear, it's time to start exploring the options.
