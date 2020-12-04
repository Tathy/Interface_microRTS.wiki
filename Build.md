This command is responsible for build structures as Base and Barracks. The build has the following textual structure:

### build(`<type>`,`<quantity>`,`<direction>`)

The picture below shows how the command is filled up by the interface.

![Build Options](imagens/build_1.png)

The option **Type** defines if you want to build a Base or a Barrack. The command will try to build how many structures the quantity parameter defines, considering how many resources your player has. The option direction is considered based on the position of the worker that will be selected to perform the action. The picture below shows one worker building a Barrack in the **UP** direction.

![Build Work](imagens/build_2.png)