# Using Vactubes (Portal 2 only)

This addon implements a dynamic vactube system similar to Valve's, including randomised objects, complex junctions and dropper support. This guide will explain the usage of the vactube system.

<br><hr>

## Using `comp_vactube_object`
Place and configure `comp_vactube_object` entities to specify which items can appear in tubes. You can specify as many as you want.

<img src="https://user-images.githubusercontent.com/48654552/123528779-82cb8780-d6ea-11eb-9383-141800a3538e.png">


> It is possible to move the origin of the entity to any place, so the center of the model can match it's position. Here, I changed it's position to match the turret model.

<img src="https://user-images.githubusercontent.com/48654552/123528919-e0140880-d6eb-11eb-9505-2117fd1891d4.png" width=50%>

> The `Weight` keyvalue will specify the number of extra 'chances' for an object to spawn. This works like a lottery - each cube has this many 'tickets', and then one is chosen randomly each time. If you have two choices with a weight of 9 and 1, the first will be chosen 90% of the time. In this example, I will set this value as 5 for the cube, 2 for the companion cube, and 1 for the turret.

<br><hr>

## Placing `comp_vactube_start`
This entity will define the start of the path that a vactube object will take. This is the place where objects will spawn.

<img src="https://user-images.githubusercontent.com/48654552/123529051-5e24df00-d6ed-11eb-9969-52fb43a902a2.png">

> The `Object Group` keyvalue offers the option to only spawn the objects inside the group specified for `comp_vactube_object`.

> It is possible to specify the minimun and maximun random delay per object spawn, but you can still spawn an object at any time with the `ForceSpawn` input.

<br><hr>

## Defining the path with `comp_vactube_junction`s.
A set of this entities will provide a path for the object to follow. This entity gives different junction types: 8 curves, 3 splitters, and the straight/scanner tube.

![image](https://user-images.githubusercontent.com/48654552/123529296-26b73200-d6ef-11eb-9b8f-ece1a08b4e62.png)

When building a path, there is no need to specify the next junction manually on every segment of the path, since the postcompiler takes care of detecting that automatically (these all still need to be rotated appropriately so the arrows point in the correct direction to be matched up by the compiler). Although it is still possible to specify the next juntion with the `Next junction (optional)` kevvalue.

This is the path I made as an example. I used the splitter type of the junction to split it into two paths.

![image](https://user-images.githubusercontent.com/48654552/123529511-2ae44f00-d6f1-11eb-886d-815c15f373ea.png)

> To join multiple back into a single pipe, simply overlap two junctions such that their outputs both point down the same route.

> To place the vactube scanner TVs, simply add a "straight" type junction inside the model, then place the `prop_dynamic`s for the screen and optionally the spinner. The screen will need the supplied `_new` model, so both orientations have all the skins. They will automatically be detected and flash on when objects pass.


<br><hr>

## Ending the path with `comp_vactube_end`.
After placing all our junctions, it's time to mark the end point of our vactube. Any object reaching here will be cleaned up.

Here, I replaced the last junctions with end points.

![image](https://user-images.githubusercontent.com/48654552/123529609-38e69f80-d6f2-11eb-81f8-900e0ad80983.png)

<br><hr>

> For droppers, place the supplied `instances/cubedropper/dropper_vactube.vmf` instance, and run a path up to the vactube end entity in the top. Place a `prop_weighted_cube` inside the dropper to specify which cube type it will spawn. The specific route leading to the dropper will be detected and only replacement cubes will be sent this way. Add a splitter just before the dropper, so the tube can have decorative items flowing through it constantly. 

> To avoid visual collisions, you may want to turn off the automatic spawning on one or more spawn points, then use the outputs on a junction to manually spawn objects in sync with another path.