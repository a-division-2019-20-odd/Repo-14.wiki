![Design 1](C:\User\LEGION\Downloads)
|Design a paper bag making machine which is portable. It aims to be semi-automatic, should be semi user-friendly and is of a good quality( Rigid, non-toxic and stable). The budget should be constrained to Rs 3000 and the size of the machine should be 2x2x2 ft. Paper Sensors should be there. The paper should be folded and glued appropriately and the shape of the bag should be rectangular with dimensions of paper bags 15x10x2 cm. Work should strictly be completed before 3 months. The machine should also give a beep sound on completion of the paper bags.|
***
### List the inputs, outputs of the system:
***
|      Inputs                                                 |    Output                                                |
|-------------------------------------------------------------|----------------------------------------------------------|
|  Electrical energy                                          | Sound energy and light energy |
|  Paper and Glue                                                     | Paper Bags  |

***
### Black Box Container:
![](https://github.com/a-division-2019-20-odd/Repo-14/blob/master/WhatsApp%20Image%202019-10-02%20at%208.57.02%20PM.jpeg)
***
### Main functions of paper bag making machine:




1)Switching on the machine.

2)Insert papers of specified dimensions.

3)Receives the paper of certain dimensions one by one.

4)Indicates the presence of paper and glue.

5)Folds the paper .

6)Paper is only folded such that the dimensions of paper bags is 15x10x2 cm.

7)The paper is glued.

8)The paper is aligned such that the dimensions are 15x10x2 cm.

9)Bags are Dispatched.

10)Stores the paper bags.

11)The machine is turned off.



***
# User Interaction System Behavior: 

|User Interaction| System Behavior                  |
|----------------|----------------------------------|
| Turn on the power supply| Machine gets activated  |
| Insert the paper        | Intake of paper         |
| | Transfers the paper into the gluing subsystem  |
| | gluing takes place |
| | transferred to folding subsystem |
| | Folding takes place and the alignment of paper is done.  |
| | The paper bag is obtained as the final output and stored in a box | 
|Collect the paper bag.| |

***
## Function tree:
![](https://github.com/a-division-2019-20-odd/Repo-14/blob/master/WhatsApp%20Image%202019-10-02%20at%208.57.02%20PM%20(1).jpeg)
## Glass box
![](https://github.com/a-division-2019-20-odd/Repo-14/blob/master/WhatsApp%20Image%202019-10-02%20at%208.57.02%20PM%20(2).jpeg)
### Morphological chart:
***
|    Functions  | Mean 1         |   Mean 2       |   Mean 3            |           Mean 4           |
|---------------|----------------|----------------|---------------------|----------------------------|
|1) Paper Input| Conveyor Belt ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSQzGC9Fd1DvkjmiKIdvhZylI7mOoidX_6CU6h5HeGXCrBUuB-3)|Rollers ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSqS4__a9kl5EFopdHEhsBq2SJNt10hRz8LjoLwCPOQUNc6BRyctQ)| By Hand ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQKerTnnjyWMqEDdhr9eu0qNQHJ5ZL8GLC2Yl79m4M56wX4GXm8Dw) | Robotic Arm         |
|2) Folding| Cylinders![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQMu0vuVcLHBMJXNSARtXB_4U4KffTvOZX58vqdLHLGU4mBp7QC) | Scales | Wooden Planks        |Steel Railings|
|3) Gluing the paper| Glue ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSFx4eMmBT5bM9c30S4He-TGdFoOmnFDGZfM9xdXCgi5NJGxWid)| Thread ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcT38UlZfagogaWJzLPZk4UKWWf14MzHrxwL8R8jp4ZTfX8Nhvdf)| Tape![](https://images.uline.com/is/image/content/dam/images/S/S0500/S-317.jpg?$Mobile_SI$&iccEmbed=1&icc=AdobeRGB) | Adhesives             |
|4) Indication of process completion| Alarm| Buzzer![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTthEENITPByOQcOOggMxV2v6YO6BldHUaMjVpEOlLL-8LoodVe)|LED Lights![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6mf8DkaYb_3Iv2i8bcWNqYevxIqGLrB2FuOpDEy4BMbcFgfQI)|Sensors                             |
|5) Transporting the paper bag| Conveyor Belt![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSQzGC9Fd1DvkjmiKIdvhZylI7mOoidX_6CU6h5HeGXCrBUuB-3)|Rollers ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSqS4__a9kl5EFopdHEhsBq2SJNt10hRz8LjoLwCPOQUNc6BRyctQ)| By Hand ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQKerTnnjyWMqEDdhr9eu0qNQHJ5ZL8GLC2Yl79m4M56wX4GXm8Dw)| | Mechanical push | Robotic Arm|

 
Objectives:  
User friendly .
Semi-automatic. 
Good quality.  
Portability.

|Objectives     | Weightage        |
|---------------|------------------|
|User friendly  |   6              |
|Semi automatic |   8              |
|Good quality   |   9              |
|Portability    |   7              |

Pugh chart

|Objectives   |Design idea 1|Design idea 2|Design idea 3|Design idea 4|
|-------------|-------------|-------------|-------------|-------------|
|user friendly|     +       |     0       |         +   |     ++      |
|Semiautomatic|    +        |    +        |      +      |    +       |
|Good quality |    -        |     -       |     +       |   ++        |
|Portability  |      +      |     ++      |     0       |    0        |
|+Score       |     21      |    22       |    23       |      34     |
| -Score      |     9       |   9         |          0  |     0       |
|Total        |     12      |13           |23           |    34       |

The best selected concept is:Design 4

Justifications

|Design Idea  |                       |   Score given   |       Justification                                    |
|-------------|-----------------------|-----------------|--------------------------------------------------------|
|       1     |User friendly          |     +           |It just requires two inputs                             |
|             |Semi automatic         |     +           |The only manual work required is feeding the paper sheet|
|             |Good Quality           |     -           |The frame work is very weak and the stands are thin     |
|             |Portability            |     +           |As it is a slim model it is easily portable             |
|         2   |User friendly          |     0           |High risk of paper sheets moving out of conveyer belt   |
|             |Semi automatic         |    +            |The user has to feed only one paper sheet               |
|             |Good quality           |     -           |Gap between the stands is more so less support          |
|             |Portability            |     ++          |since it is a small model it is easily portable         |
|          3  |User friendly          |    +            |Indicates presence of paper,only 2paper inputs required |
|             |Semi automatic         |     +           |The rollers pull the paper in & it becomes easy for user|
|             |Good quality           |     +           |Wooden frame work is used and stands have rubber grip   |
|             |Portability            |      0          |This model has greater length so portability is difficult|
|         4   |User friendly          |    ++           |Indicates presence of paper & has protective barricade  |
|             |Semi automatic         |   +             |paper input mode is easy to use                         |
|             |Good quality           |    ++           |The stands are very strong and thick and it has low elevation|
|             |Portability            |    0            |As it is a heavy model its portability is a bit difficult|
  
                                                                                                     
                                                         