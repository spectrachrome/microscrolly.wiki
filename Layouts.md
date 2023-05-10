This page describes the possible way to lay out content with `microscrolly`.

## Subsection

Provides a container which scrolls into view, goes through its content and then makes space for other content. Best suited for map movements that are synchronized with scrolling text using the timeline format, but can also underlay any other non-interactive media.

[sticky.webm](https://user-images.githubusercontent.com/94269527/228190619-2cf42a2c-bcaa-4fe6-89c2-31c215ecef03.webm)

<br />

If multiple consecutive sticky right layouts (1-3) are found, and each of them contains a map, then a subsection (as seen above) will be rendered instead. Each of the text sections should only contain one paragraph. This results in a scrollable subsection which interpolates map values such as center, zoom and layers for a smooth transition between paragraphs.

It is possible to use different indicators for the maps in the 1-3 layouts and the map will update accordingly.
Here is an example of a sticky right layout used in a subsection: 

<img width="1512" alt="Screenshot 2023-04-26 at 16 50 39" src="https://user-images.githubusercontent.com/94269527/234614727-b3e47a40-ae6c-4124-b159-4cf6a833fc53.png">

Simply stack them to create subsections.

### 2-2 Subsections

Additionally, single rows with symmetric blocks (each having a width of 2) will be compiled into a single-item subsection, with the side of text taken into account.

<!--
The following JSON example shows how a sticky section can be implemented with a map timeline:

```json
[
  {
    "width": 4,
    "id": "fwb-intro--1664366589955",
    "text": "As the winter months descend upon the picturesque city of Graz ...",
    "title": "FWB-Intro",
    "mapInfo": {
      "poi": "AT-AQ5",
      "baseLayer": "EOxCloudless 2021",
      "timeline": [
        {
          "center": {
            "lng": 15.421371,
            "lat": 46.876668
          },
          "zoom": 6,
          "duration": 0
        },
        {
          "center": {
            "lng": 15.421371,
            "lat": 47.076668
          },
          "time": "2023-01-14",
          "zoom": 11.5,
          "duration": 0.25
        },
        {
          "center": {
            "lng": 15.421371,
            "lat": 47.076668
          },
          "zoom": 11.6,
          "times": [
            "2022-09-08",
            "2022-10-08",
            "2022-11-08",
            "2022-12-08"
          ],
          "duration": 0.25,
          "layers": [
            "Averaged NO2"
          ]
        },
        {
          "center": {
            "lng": 15.421371,
            "lat": 47.076668
          },
          "zoom": 11.7,
          "duration": 0.25
        },
        {
          "center": {
            "lng": 15.421371,
            "lat": 47.076668
          },
          "zoom": 11.7,
          "duration": 0.25
        }
      ]
    }
  }
]
```
-->


## Sticky Left

Pin a media container to the right side of the screen and update its content while text scrolls by on the left side.

## Sticky Right

Pin a media container to the right side of the screen and update its content while text scrolls by on the left side.
