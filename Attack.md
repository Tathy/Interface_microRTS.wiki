Attack is a simple command that sends all units of a specific type to attack a target defined by a policy. The textual structure of the command is:

### attack(`<Type>`,`<Enemy Policy>`)

**Type** defines which unit the command will send to attack. Considering that your unit will attack another one, you need to indicate which unit will be the target. To simplify this process, there are seven policies to define the target, as the picture below shows:

![Attack](imagens/attack_1.png)

To clarify let's summarize the policies:
* **Strongest**: Select as target the enemy unit able to cause the biggest damage in the actual game. It means that the policy considers just the units that exist in the game.
* **Weakest**: Select as targeting the enemy unit able to cause less damage in the actual game.
* **Closest**: Select as targeting the enemy unit closest.
* **Farthest**: Select as targeting the enemy unit farthest.
* **Less Healthy**: Select as targeting the enemy unit with the smaller HP.
* **Most Healthy**: Select as targeting the enemy unit with the higher HP.
* **Random**: Select as targeting the enemy unit randomly.

Below, there are some pictures to illustrate how the attack works for each unit.

![Attack](imagens/attack_2.png)
![Attack](imagens/attack_3.png)
![Attack](imagens/attack_4.png)
![Attack](imagens/attack_5.png)

If you have any questions to understand the units shown in the pictures above, please look at [Units Information](https://github.com/Tathy/Interface_microRTS/wiki/Necessary-Information-about-MicroRTS)