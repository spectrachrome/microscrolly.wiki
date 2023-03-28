Welcome!

This wiki documents how stories for [`microscrolly`](https://github.com/spectrachrome/microscrolly) are defined in JSON. The format loosely resembles the custom dashboards found in [`eodash`](https://github.com/eurodatacube/eodash), especially regarding the two-dimensional array structure and the widths of individual blocks, but there are a few features setting it apart from them.

A single full-width text entry looks like this (basically the same found in [`eodash`](https://github.com/eurodatacube/eodash)):

```json
[
  {
    "width": 4,
    "text": "I am a full-width text block",
    "id": "ABC1234567890",
  }
]
```

Instead of `text`, the properties `scrub`, `image`, `video` can also be used. These take care of the different types of media used in our scrollytelling stories. For scrubbing, either a link to an MP4 video or a link to [a JSON scrubbing definition](https://github.com/spectrachrome/scrub-definition-1) can be used. The scroll position will then determine the position in the video. The `video` property provides a normal video element with controls. Furthermore, this will be soon be complemented by the scrubbable `map` property, which allows zooming and panning to locations based on scroll position.

# Layouts

A single row may contain up to four units. The following row layouts are supported at the moment:

Name | Blocks | Properties (Left) | Properties (Right) | Properties (Center) | Description |
--- | --- | --- | --- | --- | --- |
Full Width Block | `4` |  |  | `text` | Markdown text block with expansible section (usual scrolling behavior) |
Image with Text Overlay | `4` |  |  | `text`, `image` | Image in the background with scrolling text |
Video Scrubbing (full-width) | `4` |  |  | `scrub` | Scrolling position determines position in video or sequence |
Sticky Right | `1`, `3` | `text` | `image`, `iframe`, `video` or `scrub` |  | Media on the right, scrolling text on the left |
Sticky Left | `3`, `1` | `image`, `iframe`, `video` or `scrub` | `text` |  | Media on the left, scrolling text on the right |

## Sticky Section

Provides a subsection which scrolls into view, goes through its content and then makes space for other content. Best suited for map movements that are synchronized with scrolling text using the timeline format, but can also underlay any other non-interactive media.

[sticky.webm](https://user-images.githubusercontent.com/94269527/228190619-2cf42a2c-bcaa-4fe6-89c2-31c215ecef03.webm)


Now to a more complex example, a Sticky Right layout with a scrubbing video on the right:

```json
[
  {
    "width": 1,
    "text": "I am scrolling text on the left side.",
    "id": "ABC1234567890",
  },
  {
    "width": 3,
    "scrub": "https://example.com/example.mp4",
    "id": "CBA0987654321",
  }
]
```

# Building a full story

As you scroll the text through the viewport, the video plays back. If you reverse the scroll direction, so does the video. As previously mentioned, you can also link to [a `.json` file](https://github.com/spectrachrome/scrub-definition-1/blob/master/scrub.json) instead, which defines the length of an image sequence. The engine will then look for JPEG images in the same directory in the format `0001.jpg` up to the specified number and render them as a sequence.

If we combine the two previous examples in an array, we get a full story which we can give to the engine! 🎉

```json
[
  [
    {
      "width": 4,
      "text": "I am a full-width text block",
      "id": "ABC1234567890",
    }
  ],
  [
    {
      "width": 1,
      "text": "I am scrolling text on the left side.",
      "id": "ABC1234567890",
    },
    {
      "width": 3,
      "scrub": "https://example.com/example.mp4",
      "id": "CBA0987654321",
    }
  ]
]
```

