### Description
The aim of the game is to guide Piggy through the level, knocking the monsters through the holes you dig. When a monster is trapped in a hole, Piggy can then close it, causing the monster to fall down and disappear. Some monsters are more tough than others and need to fall several floors before the disappear. If Piggy is not fast enough, the trapped monster will dig itself out of the hole and become annoyed.

Piggy often finds things than can help him on his journey. Some of this items are points, others have special abilities. Most of them are automatically collected as Piggy walks over them. However, some needs to be picked up. This is done by pausing on top of the item.


### Game logic 
The game is a platform game. It has 3 floors and the ground. Floors are connected with ladders.

* The main character (aka Piggy) can `move right, left, up the ladder, down the ladder using the arrow keys`. 
* He can also `dig a hole in the floor by pressing the Space key`. 1 second of holding the Space makes 1/3 of hole. After holding it for 3 seconds - there is a whole hole. You can fall through the hole to the floor below. If there is a hole in the same place in the lower floor, then you fall further. 
* Piggy can also `fill the hole up by pressing the Shift key` (1, 2 or 3 seconds depending on the depth of the hole).

* If an `enemy touches Piggy Piggy loses 1 heart`. If he loses all hearts - the game ends.

* If an enemy `gets in a 1/3 or a 2/3 hole he gets stuck` there for 2 seconds and then move further. The hole becomes filled up. 
* If an enemy `gets in a fully ready hole Piggy should come and fill up the hole (3 sec), then the enemy falls down and dies.` (Each enemy should fall through different number of floors to die)

* An enemy can give different bonuses after his death. If Piggy doesn't take a bonus during `5 seconds the bonus vanishes`.

* **Task: kill everybody in 5 minutes.**

### Enemies characteristics:
Banana:<br />
speed -> 1x<br />
floors -> 1<br />

Pineapple:<br />
speed -> 1.2x<br />
floors -> 2<br />
// To be done

### Bonuses characteristics:
The magic ring - gives points whenever Piggy jumps through a hole<br />
The ball - use the CTRL-key to throw tennis ball at the monsters<br />
The powerglove - enables Piggy to close the holes faster<br />
The powerdrill - enables Piggy to make the holes faster<br />
The bomb - make holes much faster<br />
The rainbow - protects Piggy when he is near an enemy<br />
The magic wand - lets Piggy create magic ladder by pressing Up+Space or Down+Space. It disappears in 5 seconds and enemies can't use it<br />
The alarm clock - gives additional time (or resets timer)<br />
The racket - makes Piggy throw balls harder<br />
The book - transforms one of the items into a permanent one<br />
The trainers - lets Piggy move faster<br />

Potions:
red -flowers are coming down. Each flower costs some points.<br />
green - freezes all monsters for some time<br />
blue - transform all monsters into crystals which give Piggy points<br />
// To be done

Controls:
arrow up - climb up<br />
arrow down - climb down<br />
arrow right - move right<br />
arrow left - move left<br />
Spacebar - dig/close a hole<br />
CTRL -throw a tennis ball<br />
P - pause<br />
Esc - end the game<br />
Enter - access option<br />

### Piggy's initial characteristics:
3 hearts<br />
spade<br />
initial speed -> 1x<br />
// To be done



