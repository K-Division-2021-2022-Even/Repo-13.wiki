# Concept Evaluation and Product Architecture
## Pugh Chart
### Weights to the objectives

 Sl.No|Objectives | Weights
--|-- | --
|1|User friendly| 9
|2|Working 24/7| 7
|3|Portability | 6
|4|Semi-Automatic| 5
|5|Cost | 4
|6|Aesthetic design|3

Design Objectives | Weights | Design 1 | Design 2 | Design 3 | Design 4 | Design 5
-- | -- | -- | -- | -- | -- | --
User friendly|9| -9| 0|-9 |-9|0|
Working 24/7| 7|7|0|7|7|7|
Portability|6|-12|0|6|-12|12
Semi-Automatic|5|5|0|5|5|5|
Cost| 4 |4|0|4|-4|4
Aesthetic design|3|-3|0|-3|-3|6
Score(+)||16|0|22|12|34
Score(-)||24|0|12|28|0
Total||-8|0|10|-16|34

### Justifications for the score given

|Design Number|Objective | Score Allocated | Justification for the Score
--|-- | -- | --
1|User friendly| -9 | As there is no support is provided to punching tool
| |Working 24/7 | 7 | It is easy to use because it starts working after sensing the paper
| |Portability | -12 | It is long in shape and has more mass
| |Semi-Automatic | 5 | It takes less time to complete the operation as we have to place the paper directly at workpiece
| |Cost | 4 | The materials required to build it are less costly
| |Aesthetic design|-3| It is simplistic.
2 |User friendly | 0 | Datum
| |Working 24/7| 0 | Datum
| |Portability | 0 | Datum
| |Semi-Automatic| 0 | Datum
| |Cost | 0 | Datum
| |Aesthetic design|0| Datum
|3 |User friendly | -9 | It is not prone to any injuries as it is automatic and the person's hands stays away from the machine
| |Working 24/7| 7 | It is easy to use because of its automatic nature
| |Portability | 6 | It is comparatively shorter then datum
| |Semi-Automatic| 5 | As the operation takes less time
| |Cost | 4 | It is cost effective
| |Aesthetic design|-3| It is not that much Simple in nature.
|4 |User friendly | -9 | It is prone to any injuries as it is semi-automatic and the person should be aware of chain
| |Working 24/7 | 7 | It is not easy to use because of its automatic nature
| |Portability | -12 | It has more mass
| |Semi-Automatic| 5 | The punching operation takes more time
| |Cost | -4 | The materials required to build it are not costly
| |Aesthetic design|-3| It is Simple in nature.
| 5|User friendly| 0 | Though the person's hands will be near the machine,It is adequately safe
| |Working 24/7 | 7 | It is easy to use .Only placing the paper is enough.
| |Portability | 12 | It is small and has less mass.
| |Semi-Automatic | 5 | It is very time efficient
| |Cost | 4 | The materials required to build it are not costly
| |Aesthetic design|6| It is good

### 5.2 Selected Design

![WhatsApp Image 2022-05-26 at 9 28 34 PM](https://user-images.githubusercontent.com/104917242/170550131-f58917a5-a781-4aa1-9911-15d9c05100d8.jpeg)

### 5.3 Product Architecture

![WhatsApp Image 2022-05-26 at 9 28 34 PM](https://user-images.githubusercontent.com/104917242/170550154-06bfe15a-9dfa-4343-bca2-dade246f05f9.jpeg)

### 5.4 Function Clustering

![cluster](https://user-images.githubusercontent.com/104917242/170634736-d0ef9ae2-9344-4858-9f7f-8037770a0ba1.png)

### 5.5 Interaction between Subsystems

### Subsystem List

SL. No. | Subsystem
-- | --
1 | Handling paper unit
2 | Handling punch unit
3 | Indication unit

Handling paper unit | Handling punch unit |  Indication unit
-- | -- | --
Spatial | yes | yes
Data | no | yes
Material | yes | no

<html>
<body>

Handling punch unit | Handling paper unit | Indication unit
-- | -- | --
Spatial | yes | no
Data | yes | yes
Material | yes | no

  Indication unit |Handling paper unit  | Handling punch unit
-- | -- | --
Spatial | no | no
Data | yes | yes
Material | no | no
