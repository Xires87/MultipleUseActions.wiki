## Accessing action manager screen

You can access action manager screen by pressing " ' " after entering a world, or via Mod menu.

Everything is saved in two json files located in `.../config/frycmua/client/` folder.

## Selecting keybind to modify

The navigation, bar shown in the picture below, lets you choose which keybind's behaviour to modify. The first one is the vanilla use key and, by default, its behaviour is unchanged. If you need more keybinds, you can always add them by pressing the "+" button.

<img width="1024" height="512" alt="selecting_keybind" src="https://github.com/user-attachments/assets/133d97db-4477-4a0d-a47f-5fd1d5a3cb37" />


## Action priority

Action priority can be either "Default" or "Mixed". When it's "Default", selected keybind works the same as vanilla use key. When it's "Mixed", the keybind will try to perform active use action with highest priority - the higher the action is, the higher it's priority. If it fails, the next one is selected etc.

In the picture below, action with id: "minecraft:use_on_entity_default" has the highest priority and is the only active action, so the keybind will always try to perform "minecraft:use_on_entity_default" action.

<img width="1024" height="512" alt="mixed_enabled" src="https://github.com/user-attachments/assets/066a10fe-2d3f-4348-928a-3be5870d3a0c" />


---

After clicking one of the actions, you can change action order and enable/disable actions by clicking barrier/checkmark icon.

<img width="945" height="816" alt="enable_disable" src="https://github.com/user-attachments/assets/b444271a-df70-41f9-8a97-8e3b0168f41e" />

## Switching actions

By making you keybind switchable, you can switch between highest-priority selection and actions marked as "switchable".

In the picture below, "minecraft:bow_pull" and "minecraft:food_eat" are marked as switchable and **action priority is set to default**.
 With this setup you will be able to switch between vanilla behaviour (default action priority), pulling a bow and eating food.


<img width="1024" height="512" alt="switchable" src="https://github.com/user-attachments/assets/f3504549-d953-4985-84c3-8419a7dd755d" />

---

To switch actions, you have to use one of the special keybinds - "Next use action" or "Previous use action". They are unbound by default, so you have to set them in keybinds screen.

<img width="720" height="311" alt="keybindy_next_previous" src="https://github.com/user-attachments/assets/d831d81f-887d-422d-9eff-0aa4736f943c" />

---

You can set "Show action" to "Switch" to see which action was chosen.

<img width="1024" height="512" alt="show_switchable" src="https://github.com/user-attachments/assets/662f892d-4a21-4169-a2ae-88e2d46bcf74" />


## Locking actions

Pressing the lock icon will lock the action. TODO
