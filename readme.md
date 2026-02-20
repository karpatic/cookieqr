# Cookie QR Stamp (QR → STL Generator)

![Cookie QR Stamp preview](image.png)

Live app: https://karpatic.github.io/cookieqr/

CookieQR - Create cookie cutters from QR codes. 

Provide a URL and download **3D-printable STL files** you can use as a cookie stamp.

## What you get

- **`*-stamp.stl`**: a flat base with raised QR modules (“pixels”) you press into dough/clay.
- **`*-cutter.stl` (optional)**: an outer cutting wall exported as a separate STL.

## Quick start

1. Enter a URL/text.
2. Tune size + heights until the preview looks clean.
3. Click **Download STL(s)**.
4. Slice and 3D-print.

## Recommended settings (practical)

If scanning is unreliable, change the *geometry* first:

- **Make it bigger:** increase module size (mm) and/or overall QR size.
- **Respect the quiet zone:** keep a margin of empty modules around the QR.
- **Avoid ultra-thin features:** very small modules can merge after printing or during stamping.

For cookie stamps specifically:

- **Lower pixel height** can reduce dough suction/smearing.
- **Use the cutter wall** to keep edges crisp and to reduce sticking.
- Chill dough, and dust lightly with flour/sugar before stamping.

## Notes

- Food contact: 3D prints can be hard to sanitize. If you plan to use this with food, consider a food-safe workflow (food-safe material/coating, or use the print as a mold/master rather than direct contact).
