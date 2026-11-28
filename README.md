# Picture Upscaler: usage and image-sizing guide

Documentation for [Picture Upscaler](https://pictureupscaler.net/), an online tool for enlarging photos and artwork with AI.

This repository contains public usage documentation only. It does not contain the application's source code, an installable package, or model weights. It is maintained by the project's maker; it is not an independent review.

## Choose the size you need

The multiplier applies to both width and height. It does not describe the total number of pixels:

| Original | Setting | Expected dimensions | Pixel count relative to original |
|---|---|---|---|
| 1000 × 750 | 2× | 2000 × 1500 | 4× |
| 1000 × 750 | 4× | 4000 × 3000 | 16× |

The calculation is `output width = original width × scale` and `output height = original height × scale`. A larger multiplier raises both processing and output-size requirements. Review the expected dimensions and required credits before starting. An option that exceeds the service's output limit may be unavailable; the workflow preserves the original dimensions rather than silently resizing the input to make that option fit.

## Process a picture

1. Open the website and choose a JPG, PNG or WebP file. Drag-and-drop and clipboard paste are also supported.
2. Choose 2× or 4× and review the expected output dimensions. The app currently processes one image at a time.
3. Sign in to use your credits, then confirm the displayed credit cost before processing.
4. Compare the original and result with the slider. Inspect important details at a useful viewing size.
5. Download and keep your own copy. Credit-based downloads have no watermark.

The homepage includes a real before/after cat-photo example for inspecting the comparison interface before uploading a file.

## Understand credits

As displayed by the service on November 28, 2026:

- A new account receives six signup credits once, valid for 30 days.
- A job uses 1, 2 or 6 credits depending on its output pixel count. Six credits do not necessarily mean six pictures.
- The required cost is displayed before processing.
- Failed jobs return their reserved credits.
- Additional credits are available through paid plans. Check the live pricing page for current terms.

The signup offer is a limited trial, not unlimited free processing.

## Inspect the result before using it

AI upscaling predicts additional detail. It can change textures, small letters, logos and facial features. A higher-resolution output does not establish what an unreadable sign originally said or recover reliable evidence that was absent in the source.

For product listings, check labels, colors, stitching and materials against the source. For portraits, inspect eyes, hair and facial structure. For artwork, inspect fine lines, repeating patterns and text. Keep the original file alongside the result.

## Practical limitations

- Batch processing is not currently available.
- This is an online service, not an offline or browser-only processing package.
- Image-size limits and credit requirements apply; use the live preview to check the specific image.
- Recent result history is kept in the same browser and is not synchronized between devices. Download your own copy; clearing browser storage can remove access from the history list.
- Stored results are available for up to 30 days unless deleted earlier. Do not use result history as permanent backup.
- Upload only images you have permission to process, and review the service's current privacy and terms pages before sending sensitive images.

## Documentation feedback

If a step in this guide is unclear, open an issue describing the step and the expected behavior. Do not post private images, account details, payment references or private download links in public issues. Use the support contact on the website for account-specific help.

This guide was prepared with AI assistance and checked against the live site's displayed features. It makes no quality, speed, usage-count or search-ranking guarantees.
