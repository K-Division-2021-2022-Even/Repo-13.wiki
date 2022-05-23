# Concept Evaluation and Product Architecture
## Establishing functions
## Pugh Chart
### 5.1 Justifications for the score given
<html>
<body>

<html>
<body>

### Weights to the objectives

Objectives | Weights
-- | --
Safety | 9
Ease of use | 7
Portability | 6
Use of standard parts | 5
Cost | 2

|Design Objectives | Weights | Design 1 | Design 2 | Design 3 | Design 4|
|------------------|---------|----------|----------|----------|---------|
Safety | 9 | (+) | (+) | (++) | Datum
Ease of use | 7 | 0 | 0 | (+) | Datum
Portability | 6 | (--) | (-) | (-) | Datum
Use of standard parts | 5 | (+) | (+) | (+) | Datum
Cost | 2 | 0 | 0 | (-) | Datum
Score(+) |   | 14 | 14 | 23 | 0
Score (-) |   | -12 | -6 | -8 | 0
Total |   | 2 | 8 | 15 | 0

</body>
</html>

### Justifications for the score given

<html>
<body>

Design No. | Objective | Score Allocated | Justification for the Score
-- | -- | -- | --
1 | Safety | 9 | |it is safer than datum
| |Ease of Use | 0 | |it is easily used as datum
| |Portability | -12 | |it is difficult to be moved
| |Use of Standard Parts | 5 | |the used parts are standard
| |Cost | 0 | |the cost is same as datum
2 | Safety | 9 | |safety is better than datum
| |Ease of Use | 0 | |handling is similar to datum
| |Portability | -6 | |it is difficult to be moved
| |Use of Standard Parts | 5 | |the used parts are standard
| |Cost | 0 | |the cost is same as datum
3 | Safety | 18 | |it is very safe to use
| |Ease of Use | 7 | |more easy to use
| |Portability | -6 | |it is difficult to be moved
| |Use of Standard Parts | 5 | |the used parts are standard
| |Cost | -2 | |it is not cost efficient
4 | Safety | 0 | |Datum
| |Ease of Use | 0 | |Datum
| |Portability | 0 | |Datum
| |Use of Standard Parts | 0 | |Datum
| |Cost | 0 | |Datum

### 5.2 Selected Design

### 5.3 Product Architecture

### 5.4 Function Clustering

![Untitled2](https://user-images.githubusercontent.com/104917242/169845374-120f446b-49d9-4168-b4bb-735ed6a20f5d.png)

### 5.5 Interaction between Subsystems

<html>
<body>

### Subsystem List

SL. No. | Subsystem
-- | --
1 | Handling paper unit
2 | Handling punch unit
3 | Indication unit

</body>
</html>

<html>
<body>
<!--StartFragment--><google-sheets-html-origin><style type="text/css"><!--td {border: 1px solid #ccc;}br {mso-data-placement:same-cell;}--></style>

Subsystem 1 | Subsystem 2 | Subsystem 3
-- | -- | --
Spatial | yes | yes
Data | no | yes
Material | yes | no

<html>
<body>

Subsystem 2 | Subsystem 1 | Subsystem 3
-- | -- | --
Spatial | yes | no
Data | yes | yes
Material | yes | no

<html>
<body>

Subsystem 3 | Subsystem 1 | Subsystem 2
-- | -- | --
Spatial | no | no
Data | yes | yes
Material | no | no
