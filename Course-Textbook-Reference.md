## Systematic Approach to Learning Robot Programming with ROS by Wyatt Newman

Try to be familiar with baxter and object grapper. CUHK students should have free access to oreilly learning resource.

[Chapter 14 Arm Control with Baxter Simulator](https://learning.oreilly.com/library/view/a-systematic-approach/9781498777872/xhtml/ch14.xhtml#chapter14)

[Chapter 15 An Object-Grabber Package](https://learning.oreilly.com/library/view/a-systematic-approach/9781498777872/xhtml/ch15.xhtml#chapter15)

### 15.5 EXAMPLE OBJECT-GRABBER ACTION CLIENT

* Spawn the table and block
```
roslaunch exmpl_models add_table_and_block.launch
```

* Reset state
```
rosrun example_gazebo_set_state reset_block_state
```

### With camera
[Chapter 16 PerceptionBased Manipulation](https://learning.oreilly.com/library/view/a-systematic-approach/9781498777872/xhtml/ch16.xhtml#chapter16)