## Overview

This page is dedicated to documenting the hardware/software interface present for each of the robots. This includes which motor IDs are associated with which motors in software as well as which remote switches activate which commands.

<!-- I hope to have this automated at some point, drawing meta data from *_control.cpp -->
## Soldier

### Remote

| Command Mapping | Command |

### CAN Bus 1

| Motor Number | CAN ID | Motor Name |
| ---          | ---    | ---        |
| 1            | 0x201  | Left friction wheel motor |
| 2            | 0x202  | Right friction wheel motor |
| 5            | 0x205  | Yaw gimbal |
| 6            | 0x206  | Pitch gimbal |
| 7            | 0x207  | Agitator motor |
| 8            | 0x208  | Hopper cover motor |

### CAN Bus 2

| Motor Number | CAN ID | Motor Name |
| ---          | ---    | ---        |
| 1            | 0x201  | Right front chassis drive motor |
| 2            | 0x202  | Left front chassis drive motor |
| 3            | 0x203  | Left back chassis drive motor |
| 4            | 0x204  | Right back chassis drive motor |

## Hero

### Remote

| Command Mapping | Command |

### CAN Bus 1

| Motor Number | CAN ID | Motor Name |
| ---          | ---    | ---        |
| 1            | 0x201  | Left friction wheel motor |
| 2            | 0x202  | Right friction wheel motor |
| 5            | 0x205  | Yaw gimbal |
| 6            | 0x206  | Pitch gimbal |
| 7            | 0x207  | Waterwheel motor |
| 8            | 0x208  | Agitator pusher motor |

### CAN Bus 2

| Motor Number | CAN ID | Motor Name |
| ---          | ---    | ---        |
| 1            | 0x201  | Right front chassis drive motor |
| 2            | 0x202  | Left front chassis drive motor |
| 3            | 0x203  | Left back chassis drive motor |
| 4            | 0x204  | Right back chassis drive motor |

## Sentinel

### Remote

| Command Mapping | Command |

### CAN Bus 1

| Motor Number | CAN ID | Motor Name |
| ---          | ---    | ---        |
| 1            | 0x201  | Left lower friction wheel motor |
| 2            | 0x202  | Right lower friction wheel motor |
| 3            | 0x203  | Left upper friction wheel motor |
| 4            | 0x204  | Right upper friction wheel motor |
| 5            | 0x205  | Left drive motor |
| 6            | 0x206  | Right drive motor |
| 7            | 0x207  | Agitator motor |

### CAN Bus 2

| Motor Number | CAN ID | Motor Name |
| ---          | ---    | ---        |
| 5            | 0x205  | Yaw gimbal |
| 6            | 0x206  | Pitch gimbal |
