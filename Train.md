The Train is a simple command applied over Bases and Barracks that your player controls. The command follows the textual structure below:

### train(`<Type>`,`<Quantity>`,`<Direction>`)

Probably you are asking yourself: "Do I not need to select which structure will be responsible by train the units?"
To simplify the strategy the command select which structure is available to perform the action considering the type of units that you want to train. If you define **Type** equal to **Worker**, **Train** will select a **Base** to train your units. If you have more than one structure able to perform your strategy, the command will work with it and allocate tasks for different structures. 

The interface helps you to build this command by organizing these options graphically as shown in the picture below.

![Train](imagens/train_1.png)

The parameter **Direction** can be selected as the four basic directions (Right, Left, Up, and Down) and a special option called EnemyDir, or Enemy Direction, EnemyDir indicate the structure to train units prioritizing the direction in that the enemy is placed. The picture below shows a Base finishing the training of workers in the UP direction.

![Train](imagens/train_2.png)