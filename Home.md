Welcome!

This wiki documents how stories for [`microscrolly`](https://github.com/spectrachrome/microscrolly) are defined in JSON. The format loosely resembles the custom dashboards found in [`eodash`](https://github.com/eurodatacube/eodash), especially regarding the two-dimensional array structure and the widths of individual blocks, but there are a few features setting it apart from custom dashboards.

A single full-width text entry looks like this:

```
{
    "width": 4,
    "text": "I am a full-width text block",
    "id": "FWB0-1671467175550",
    "title": "FWB0"
}
```

Instead of `text`, the properties `scrub`, `image`, `video` (and soon `map`) can also be used. These take care of the different types of media used in our scrollytelling stories. For scrubbing, either a link to an MP4 video or a link to [a JSON scrubbing definition](https://github.com/spectrachrome/scrub-definition-1).

