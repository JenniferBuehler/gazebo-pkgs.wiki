Especially in older Gazebo versions (<2), the robot may display strange behaviour when grasping an object: It may wobble, explode, or fly off into space.
This is because the physics engine is not optimized for grasping yet. The plugin provided in the package [gazebo_grasp_plugin][gazebo_grasp_plugin]
helps to overcome such issues.

In newer Gazebo versions (>2), the robot may not display strange behaviour any more when grasping, but the object to be grasped
may still slip off the robot hand.
It may be possible to get the robot to grasp the object still, by adjusting the material properties of object and gripper.
The force applied to the object by the robot also plays a role.
However this may require quite a bit of fine-tuning of the robot URDF and object properties. If this is not of immediate priority to a project,
instead it may be easier to use the Gazebo grasp plugin provided in this package.

### How it works


The plugin is inspired by [gazebo::physics::Gripper][gazebo_Gripper].
It fixes an object which is grasped to the robot hand to avoid problems with physics
engines and to help the object staying in the robot hand without slipping out.

An object is detected as "grasped" as soon as two opposing forces are applied *by the gripper links*
on an object. The object is then fixed to the palm or hand link. As soon as this criterion does 
not hold any more (e.g. the gripper opens), the object is detached again.

This plugin has no dependencies on ROS. It can run in the background and works automatically
for all objects grasped such that the gripper applies two opposing forces (tolerances for the
criterion "opposing" can be set in the source code, it is planned to make this a parameter as well).
 
The implementation is a **model plugin**, so you have to load the model plugin from the robot URDF:
 
```xml
<gazebo>
    <plugin name="gazebo_grasp_fix" filename="libgazebo_grasp_fix.so">
        <palm_link> hand_link_name  </palm_link>
        <gripper_link> finger_index_link_1 </gripper_link>
        <gripper_link> finger_index_link_2 </gripper_link>
        <gripper_link> ... </gripper_link>
    </plugin>
</gazebo>
```

* the ``<palm_link>`` has to be the link to which the finger joints are attached.
* the ``<gripper_link>`` tags have to include *all* link names of the gripper/hand which are used to
    actively grasp objects (these are the links which determine whether a "grasp" exists according to 
    above described criterion).

**Important**

The link names you specify are *not necessarily* the ones which are published on /tf, if you are
using ROS. They **must be the link names used in Gazebo**.
Gazebo joins chains of fixed links into one, so if you have a chain of several links joined by
fixed joints, it will become one single link in Gazebo, and the name may change. To find out
which link names you have to put into the ``<palm_link>`` and ``<gripper_link>`` tags, it is easiest
if you just launch your robot in Gazebo, and look up how the links are called on the left-hand side properties
window. In the "World" tab, expand "Models" to find your robot, then expand this to see the links of your robot
(some joints are listed there as well). You can click on them to highlight them in Gazebo. For example,
for the Jaco robot on the table, it looks like this:

[[https://github.com/JenniferBuehler/gazebo-pkgs/wiki/images/JacoGazeboLinkNames.png|JacoLinkNames]]

The palm link is the link to which the object will be attached, therefore it should be the link
before the gripper joints. There should be *no other movable joints* between
the palm link and the gripper joints. While it would still work in terms of attaching the object, 
if any joints in-between palm link and gripper joints move, the object would move out of the grip.

**Grasp tutorials**

There is a tutorial in the [grasp-execution-pkgs wiki][grasp_execution_jaco_tutorial] which demonstrates
the use of this plugin with the Jaco example in [jaco-arm-pkgs][jaco-arm-pkgs].

[gazebo_grasp_plugin]: https://github.com/JenniferBuehler/gazebo-pkgs/tree/master/gazebo_grasp_plugin
[gazebo_Gripper]: https://osrf-distributions.s3.amazonaws.com/gazebo/api/dev/classgazebo_1_1physics_1_1Gripper.html
[grasp_execution_jaco_tutorial]: https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/Grasping-with-Jaco-in-Gazebo
[jaco-arm-pkgs]: https://github.com/JenniferBuehler/jaco-arm-pkgs
