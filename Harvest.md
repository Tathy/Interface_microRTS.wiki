Harvest is a simple command that sends a number of units to collect resources. The textual structure of this command is:

###  harvest(`<quantity>`)

Harvest is an action that only is performed by the Workers. To simplify the command, it only asks how many workers you want to use in the process to collect resources. By default, the workers will harvest from the closest collection point. The graphical method to build a Harvest command is shown below:

![](imagens/harv_1.png)

When one worker gets the resource from a collection point, it reduces the number of resources available in the collection point, as the pictures below illustrate. The total quantity of resources, that a player owns, is updated after the workers deliver the resource in a Base.

![](imagens/harv_2.png) ![](imagens/harv_3.png)