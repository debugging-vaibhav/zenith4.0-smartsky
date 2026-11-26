# SmartSky at Zenith 4.0

SmartSky's entry for the [Zenith 4.0](https://zenith4-0.devfolio.co) hackathon at J.C. Bose University in 2025. It took second prize.

This repository is [MAVProxy](https://github.com/ArduPilot/MAVProxy), the MAVLink ground station from the ArduPilot project, with our changes on top. MAVProxy is not our work. It is released under the GNU General Public License v3 or later, and so is everything here. See `COPYING.txt`.

## What we changed

- `MAVProxy/modules/mavproxy_chat/`: MAVProxy's OpenAI chat module, set up as a "UTM Manager Assistant" (UTM is unmanned traffic management), with the MAVLink definition files the assistant is given.
- `realtimeAI/main.py`: a YOLOv8 script that detects objects in a camera feed with OpenCV.
- `mav.parm` and `MAVProxy/mav.parm`: saved vehicle parameter files.

## Stated limits

- This is hackathon code and it has not been maintained since.
- The detection script draws boxes on a camera feed and prints what it sees. It does not send anything to the vehicle.
- The chat module needs your own OpenAI API key.
- Our changes are a small part of the code. Almost all of it is MAVProxy.

## MAVProxy

For MAVProxy itself, its documentation and its maintainers, see https://ardupilot.org/mavproxy/index.html. Lead developers: Andrew Tridgell and Peter Barker.
