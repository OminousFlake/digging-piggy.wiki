### Game logic 
The game is a platform game. It has 3 flours and the ground. Flours are connected with ladders.

* The main character (aka Piggy) can `move right, left, up the ladder, down the ladder using the arrow keys`. 
* He can also `dig a hole in the floor by pressing the Space key`. 1 second of holding the Space makes 1/3 of hole. After holding it for 3 seconds - there is a whole hole. You can fall through the hole to the flour below. If there is a hole in the same place in the lower flour, then you fall further. 
* Piggy can also `fill the hole up by pressing the Shift key` (1, 2 or 3 seconds depending on the depth of the hole).

* If an `enemy touches Piggy Piggy loses 1 heart`. If he loses all hearts - the game ends.

* If an enemy `gets in a 1/3 or a 2/3 hole he gets stuck` there for 2 seconds and then move further. The hole becomes filled up. 
* If an enemy `gets in a fully ready hole Piggy should come and fill up the hole (3 sec), then the enemy falls down and dies.` (Each enemy should fall through different number of flours to die)

* An enemy can give different bonuses after his death. If Piggy doesn't take a bonus during `5 seconds the bonus vanishes`.

* **Task: kill everybody in 5 minutes.**

### Enemies characteristics:
Banana:
speed -> 1x
floors -> 1

Pineapple:
speed -> 1.2x
floors -> 2
// To be done

### Bonuses characteristics:
ring - gives extra points for jumping over the holes
ball - throw it into enemies by pressing Cntrl.
glove - fill the holes up faster
blue spade - dig the holes faster
bomb - make holes much faster
rainbow - protect Piggy when he is near an enemy
wand - let Piggy create magic ladder by pressing Up+Space or Down+Space. It disappears in 5 seconds and enemies can use it.
clock - giver additional time
racket - makes you throws more forceful
book - Piggy doesn't lose one of objects after death
boot - lets Piggy move faster

Potions:
red -flowers are coming down. Each flower costs some points.
green - freezes all monsters for some time
blue - transform all monsters into crystals which give Piggy points
// To be done

### Piggy's initial characteristics:
3 hearts
spade
initial speed -> 1x
// To be done



