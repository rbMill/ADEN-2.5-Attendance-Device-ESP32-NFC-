# ADEN 2.5 Attendance Device

A self-contained attendance recorder built around an ESP32-S3, in a 3D printed enclosure shaped like a small arcade cabinet. Student project by a team of five, Batangas State University, 2026.

| Breadboard | Internal frame | Finished device |
| --- | --- | --- |
| ![Breadboard stage](images/aden-breadboard.jpg) | ![Internal frame](images/aden-frame.jpg) | ![Finished enclosure](images/aden-finished.jpg) |

## Problem

Calling names takes class time, and paper sheets are easy to lose or falsify. ADEN records time in and time out on a dedicated device. Students enter their student code on the touchscreen.

## Hardware

- ESP32-S3
- SPI TFT touchscreen
- NFC module (installed, not working yet)
- Real-time clock
- PIR motion sensor
- Speaker for audio prompts

## How the firmware works

- **State machine.** The device moves between an idle clock, the entry screen and the record view, and returns to idle after 10 seconds without input.
- **Touch filtering.** Ten touch samples are collected and the most frequent key is accepted.
- **Local storage first.** Records are saved to flash memory before they are sent by Wi-Fi, so a dropped connection does not lose data.

## Results from the team report

| Test | Trials | Passed | Rate |
| --- | ---: | ---: | ---: |
| Attendance logging, four class sections | 119 | 118 | 99.2% |
| Rejection of repeated entries | 11 | 11 | 100% |
| Touch interface response | 30 | 30 | 100% |
| Motion sensor wake-up | 20 | 18 | 90% |
| Wi-Fi transmission | 10 | 9 | 90% |

One full entry takes about 3.0 seconds. The motion sensor did not detect a person at 250 cm.

## My part

Rei Benedict L. Millano: firmware logic, touchscreen interface and enclosure. AI tools assisted with the code.

## Repository status

NFC card reading does not work yet because of driver problems. The firmware and enclosure files have not been uploaded yet.
