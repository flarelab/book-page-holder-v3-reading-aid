# Book Page Holder — thumb-mounted reading aid

Print file for the **[Book Page Holder V3 Reading Aid](https://flarelab.com/products/book-page-holder-v3-reading-aid)**, sold by [Flarelab](https://flarelab.com/).

A one-hand book holder — slip your thumb through the central hole and the two flat wings press down on facing pages so the book stays open while you eat, drink, or gesture wildly.

## Print settings (recommended)

| Setting       | Value          |
|---------------|----------------|
| Material      | PLA or PETG    |
| Layer height  | 0.2 mm         |
| Infill        | 20 %           |
| Walls         | 3 perimeters   |
| Supports      | None           |
| Print time    | ~30 minutes    |

## Notes

- Thumb hole is 18 mm diameter (9 mm radius). Fits most adults comfortably. If it's tight, sand the inside slightly, or edit `_generate.py` to bump `HOLE_R` to 10 mm.
- The overall shape is 60 × 25 mm × 6 mm thick — small enough to slip into a jacket pocket, big enough to hold most paperbacks open.
- The wings on either side of the hole are what press the pages down. Their width and stiffness are set by the plate dimensions.
- This is a simplified flat design. The finished Flarelab product may include contoured wings, textured grip, or brand marking — see the product page.

## Adapting the fit

Edit these constants in `_generate.py`:

```python
PLATE_W = 60.0    # total width across both wings
PLATE_H = 25.0    # vertical size
HOLE_R  = 9.0     # thumb hole radius
```

Re-run `python _generate.py` to produce a new STL.

## License

MIT — see [LICENSE](LICENSE).

## Got stuck?

Drop by [flarelab.com](https://flarelab.com/) — happy to help our customers get printing.
