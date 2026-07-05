A robotic laser to entertain your cats! It works well with Home Assistant and ESPHome, but you can of course do the electronics however you like.

There are similar ones available on Thingiverse and [Printables](https://www.printables.com/model/579611-the-catomater-v-19-a-cat-automater-maybe-ceilingwa) but I encountered various problems with the designs. Some were too big, some were meant to be battery-powered (this one is not), and none of them seemed to fit the parts that I bought (the ones that were cheap and available). So I mostly redesigned it.

## ESPHome and Home Assistant

All laser movement logic runs on the ESP32 itself, so Home Assistant is only needed for configuration and triggering. No network dependency during play sessions.

The ESPHome firmware has a built-in **Entertainment Mode** switch. When turned on, it runs the laser through six cat-like movement behaviors at a 50ms tick rate:

- **Freeze** -- holds still with occasional micro-twitches (mimics a bug sitting still)
- **Dart** -- quick ease-out dash to a new position
- **Skitter** -- erratic random-walk jitter
- **Circle** -- smooth arc in a random direction
- **Waggle** -- oscillates back and forth along a random axis
- **Creep** -- slow, steady slide to a new position

These chain together with weighted transitions (e.g., a dart is often followed by a freeze). The session automatically stops after the configured session length.

Full ESPHome config, Home Assistant automation, and wiring details are on the [GitHub repo](https://github.com/wtadler/cat-laser).

### Home Assistant Helper

Create a **Dropdown helper** (`input_select.cat_laser_area`) in the Home Assistant UI to quickly switch between predefined areas. The format of each option is `NAME [(X_MIN, Y_MIN), (X_MAX, Y_MAX)]`, for example:

- `Full area [(-100, 15), (100, 100)]`
- `Rug only [(-34, 41), (6, 100)]`

Use the manual Servo X/Y number controls first to figure out the coordinate values that map to your room.

## Parts

- Two servos (I bought [these](https://www.amazon.com/gp/product/B09V5BR7J5/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1))
- One laser (I bought [this](https://www.aliexpress.us/item/3256801081843129.html?spm=a2g0o.order_list.order_list_main.11.36441802GzInXZ&gatewayAdapt=glo2usa), the 1 mW PMMA version)
- An ESP32 (or ESP8266)
- Wires, wago nuts, an AC adapter for your ESP, etc.

## Assembly

Assembly should be pretty self-explanatory. I used the screws and parts that came with the servos. I used a dab of hot glue where the laser wires exit the holder, on the outside, to hold the laser in place.

I recommend positioning it on a high shelf and putting it on its side as pictured. That keeps it out of reach from the cats and lets the laser access more floor space.

## 3D Printed Parts

This model requires four printed parts. I reused one part (the Y Servo holder) from [this thing](https://www.thingiverse.com/thing:3893386) but remade the other three. You can edit those three parts according to your own specs by duplicating the plans at [this OnShape link](https://cad.onshape.com/documents/48684ca2fe64161dda2e1477/w/76a3e334dc2296efaf973b83/e/fca62197cd7ba9e3b36b3fbe?renderMode=0&uiState=6755b6d7c5bba22640473fb7).
