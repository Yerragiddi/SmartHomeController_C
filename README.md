# Smart Home Controller — C State Machine

A desktop C simulation of a button-driven smart-home controller. It models eight devices with a single 8-bit bitmask and uses a finite-state machine to manage four operating modes.

## Design

| Mode | Short press action | Next mode on long press |
|---|---|---|
| Regular | Toggle light | Work |
| Work | Toggle curtain | Music |
| Music | Toggle headphones | Movie |
| Movie | Toggle TV | Regular |

Mode entry sets a predefined device bitmask. Button transitions generate press events independently of mode selection.

## Run locally

```sh
gcc -std=c11 -Wall -Wextra SmartHomeController.c -o smart_home
./smart_home
```

Enter 1 to press and 0 to release. The timer increments once per input loop, not in real milliseconds: a long press currently requires 1,000 simulated ticks. This is a console prototype, not firmware connected to appliances.

## Embedded concepts

Bitwise set/toggle operations, event handling, state transitions, and separating mode-entry actions from event processing.

## Next steps

Use a real monotonic clock or hardware timer, debounce physical buttons, and add unit tests for mode transitions.
