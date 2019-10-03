|                                             PROBLEM DEFINITION                                                          |                  
|-------------------------------------------------------------------------------------------------------------------------|                                        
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
![black box](https://github.com/a-division-2019-20-odd/Repo-14/blob/master/Black%20box.jpg)
***
### Main functions of paper bag making machine:

1)Switching on the machine.

2)The Machine Starts.

3)Insert papers of specified dimensions.

4)Receives the paper of certain dimensions one by one.

5)Indicates the presence of paper and glue.

6)Folds the paper .

7)Paper is only folded such that the dimensions of paper bags is 15x10x2 cm.

8)The paper is glued.

9)The paper is aligned such that the dimensions are 15x10x2 cm.

10)Bags are Dispatched.

11)Stores the paper bags.

12)The machine is turned off.

13)The machine stops.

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
![functional tree](https://github.com/a-division-2019-20-odd/Repo-14/blob/master/functional%20tree%20new.jpg)
Glass box
![glass box](https://github.com/a-division-2019-20-odd/Repo-14/blob/master/Glass%20box.jpg)
### Morphological chart:
***
|    Functions  | Mean 1         |   Mean 2       |   Mean 3            |           Mean 4           |
|---------------|----------------|----------------|---------------------|----------------------------|
|1) Paper Input| Conveyor Belt ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSQzGC9Fd1DvkjmiKIdvhZylI7mOoidX_6CU6h5HeGXCrBUuB-3)|Rollers ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSqS4__a9kl5EFopdHEhsBq2SJNt10hRz8LjoLwCPOQUNc6BRyctQ)| By Hand ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQKerTnnjyWMqEDdhr9eu0qNQHJ5ZL8GLC2Yl79m4M56wX4GXm8Dw) | Robotic Arm         |
|2) Folding| Cylinders![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQMu0vuVcLHBMJXNSARtXB_4U4KffTvOZX58vqdLHLGU4mBp7QC) | Scales | Wooden Planks        |Steel Railings|
|3) Gluing the paper| Glue ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSFx4eMmBT5bM9c30S4He-TGdFoOmnFDGZfM9xdXCgi5NJGxWid)| Thread ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcT38UlZfagogaWJzLPZk4UKWWf14MzHrxwL8R8jp4ZTfX8Nhvdf)| Tape![](https://images.uline.com/is/image/content/dam/images/S/S0500/S-317.jpg?$Mobile_SI$&iccEmbed=1&icc=AdobeRGB) | Adhesives             |
|4) Indication of process completion| Alarm| Buzzer![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTthEENITPByOQcOOggMxV2v6YO6BldHUaMjVpEOlLL-8LoodVe)|LED Lights![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6mf8DkaYb_3Iv2i8bcWNqYevxIqGLrB2FuOpDEy4BMbcFgfQI)|Sensors                             |
|5) Transporting the paper bag| Conveyor Belt![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSQzGC9Fd1DvkjmiKIdvhZylI7mOoidX_6CU6h5HeGXCrBUuB-3)|Rollers ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSqS4__a9kl5EFopdHEhsBq2SJNt10hRz8LjoLwCPOQUNc6BRyctQ)| By Hand ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQKerTnnjyWMqEDdhr9eu0qNQHJ5ZL8GLC2Yl79m4M56wX4GXm8Dw)| Rollers ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSqS4__a9kl5EFopdHEhsBq2SJNt10hRz8LjoLwCPOQUNc6BRyctQ) | Mechanical push | Robotic Arm|
***

![design 1](https://github.com/a-division-2019-20-odd/Repo-14/blob/master/design%201.jfif)
# Design 1
***
![design 2](https://github.com/a-division-2019-20-odd/Repo-14/blob/master/design%202.jfif)
# Design 2
***
![design 3](https://github.com/a-division-2019-20-odd/Repo-14/blob/master/design%203.jfif)
# Design 3
***
 
