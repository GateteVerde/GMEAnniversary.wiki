So you want to add new enemies to the engine, this guide will cover ya.

# Introduction
Enemies have three different parent objects which are the following.

### **obj_enemyparent**
This one is used for limited enemies, such as bullet bills.

### **obj_deactenemyparent**
This one is used for in-room enemies, which will be deactivated when outside the view.

### **obj_subconenemyparent**
This one is used for enemies that are solid on top, I will explain this in a moment.

## Goomba Example
![Goomba Example](https://imgur.com/PIdpucy.png)

Goombas are vulnerable to stomps, vulnerable to all projectiles and can be eaten by yoshi. This enemy uses **obj_deactenemyparent** as base.

## Shyguy Example
![Shyguy Example](https://imgur.com/O12yifV.png)

Shyguys are not vulnerable to stomps due they are solid on top, invulnerable to fireballs and can be eaten by yoshi. This enemy uses **obj_subconenemyparent** as base.

# Step events
In the **Step** event you write the behaviour of the enemy, you can use **event_inherited()** to use the default movement script.

Conveyor belt, lava and moving platform collisions are handled in the **End Step** event. I suggest adding animations in there as well. 
![Step Event Example](https://imgur.com/DbyOWE3.png)