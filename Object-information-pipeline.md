The recognition of objects when working with Gazebo is handled by several nodes.
There is a dataflow of object information between those nodes, which are explained
in the following.
Particular notion is given to ROS parameters required to connect the data flow.


[[https://github.com/JenniferBuehler/gazebo-pkgs/wiki/images/ObjectPipeline.png|Gazebo]]


**Node 1. Gazebo object information service**

The "Gazebo object information service" is a Gazebo plugin called
*libgazebo_object_info.so*, which is included in the package [gazebo_state_plugins][gazebo_state_plugins].
It provides a service which can be used to request object information.

Check the following ROS parameters which should have
been set by *gazebo_state_plugins/launch/plugin_loader.launch*:

``rosed gazebo_state_plugins GazeboObjectInfo.yaml``

* Pay attention to the topic set in the parameter *request_object_service*, as you will
    need to use the same in Nodes 2) and 3). 
* *publish_world_objects* should be set to false because we are publishing the information
    from our fake object recognition. Setting this option to true is only for test purposes.
    When false, the setting of *world_objects_topic* will be ignored.
* *objects_frame_id* should be "world" or whatever else is set to be Gazebos top-level world frame.


**Node 2. MoveIt! collision object generator**

The "MoveIt! collision object generator" in package [object_moveit][object_moveit]
subscribes to messages of type [object_msgs/Object][Object.msg], 
converts them to the right message type accepted by MoveIt!, and then forwards
that information to MoveIt! every time such a [object_msgs/Object][Object.msg] message arrives.

The collision object generator is a node which constantly runs in the background and
should have been launched with
*object_moveit/launch/collision_object_generator.launch*.

The parameters of this ROS node can be set in:

``rosed object_moveit CollisionObjectsGenerator.yaml``

* Make sure that *moveit_get_planning_scene_topic* and *collision_object_topic* are
    set to the right topic names of MoveIt!, but the defaults should normally work.
* Important is the parameter *request_object_service* which has to be the same as
    in the Gazebo object info service (see Node 1. above).
* Also pay attention to the *world_objects_topic* which will need to be the same
    for the fake object detection (see Node 3. below).
* *use_planning_scene_diff* usually should be true as this works better, but you may
    also try to use *false* instead.

*Note*

The only reason the collision object generator *only* queries the Gazebo object
information in cases in which the geometry has to be re-aquired because the
MoveIt! node lost information about the object (e.g. the MoveIt! node is restarted).
This is why it is labeled "[Fallback]" an the graphic above.
Otherwise, the collision object generator is independent of the Gazebo object
information.
The dependency is only linked to a service of type [object_msgs/ObjectInfo.srv][ObjectInfo.srv],
so the "Gazebo object information" can be exchanged with any other implementation
as long as it provides this service as well.


**Node 3. Fake object recognition**

The "fake object recognition" can be used to simulate a
continuous recognition of some objects in the scene.
For each object recognized, it will send out an [object_msgs/Object][Object.msg]
message which can be received by the MoveIt! collision object
generator (Node 2 above).

The continous recognition of selected objects is achieved by
querying the Gazebo object information service (Node 1 above) to
retrieve the most recent state of the object, before it is
then published as [object_msgs/Object][Object.msg].

The fake object recognition node can be instructed to either

* repeat the publishing of the *most recent* information read from Gazebo, or
* only recognize the object once, each time the fake object recognition service is called.

The fake object recognition node should have been launched with
*gazebo_test_tools/launch/fake_object_recognizer.launch*.

To add an object to be reconized, the following command has to
be sent to the fake object recognition:

``rosrun gazebo_test_tools fake_object_recognizer_cmd <object name> <repeat>``

where ``<repeat>`` is 0 or 1 and triggers the repeated, or once-only object
recognition action.    
*Note:* Given that the object is expected to move (e.g. after it has been
picked up by the robot), it is better to have repeat on true and
keep re-publishing the objects most recent state in Gazebo,
so that MoveIt! can consider it in future motion plans.

Parameters for the fake object recognizer can be set in

``rosed gazebo_test_tools FakeObjectRecognizer.yaml``

or whichever other YAML file you decide to use in place of this default.

* *recognize_object_service* is the service provided by this node and
    which is used by the command ``rosrun gazebo_test_tools fake_object_recognizer_cmd``.
* *objects_topic* should be the same as for the MoveIt! collision object
    generator (Node 2. above), where the ROS parameter is named *world_objects_topic*.
* *request_object_service* has to be the same as
    in the Gazebo object info service (see Node 1. above).


**Why so many nodes?**

The justification for this set-up is as follows:

* The object recognition should plug in with any other algorithm at some stage, in
    place of fake object recognition with Gazebo (Node 3 above).
    Hence, the fake object recognition should be its own package which can be replaced individually.
* There will always be a need for a separate MoveIt! collision object generator (Node 2 above)
    which specifically sends on any object information to MoveIt!. This should be a node which
    can work with any way the object information is obtained - be it with the fake, or real
    object recognition. It should also not depend on Gazebo, because it would be good
    to use it with the real robot just the same. Hence, it must be its own package.
* The Gazebo object information service (Node 1 above) is specifically to obtain
    messages in the standard [object_msgs/Object][Object.msg] format. It is the only node which
    directly queries Gazebo, so there do not have to be other nodes which act as a
    Gazebo plugin.
* The general implementation of *object_msgs* was decided upon at the time to avoid
    dependencies of any of the packages to a specific message package, like for example
    [object_recognition_msgs][object_recognition_msgs]. While it would be good to use 
    a common message type like [object_recognition_msgs/RecognizedObject][RecognizedObject.msg] instead, it 
    will require a bit more work to make it compatible with [moveit_msgs/CollisionObject][CollisionObject.msg],
    which has the "primitives" field which is used in Nodes 1 and 2. Aside from that,
    specific services have to be added as a message package anyway.
    A future migration away from [object_msgs][object_msgs] to
    [object_recognition_msgs][object_recognition_msgs] is possible,
    but it will require a bit more work.


*Additional info:* The package [gazebo_state_plugins][gazebo_state_plugins] also offers
the functionality to publish *all* gazebo objects such that they
are received by the MoveIt! collision object generator directly, without the
"detour" around the fake object recognition. But we want more control, in that we
want it to use *only* the objects which we have explicitly set
as "recognized", and *only* for the duration as they have been set to be "recognized".
This more closely mimmicks the behaviour of a real object recognition system.

[gazebo_state_plugins]: https://github.com/JenniferBuehler/gazebo-pkgs/tree/master/gazebo_state_plugins 
[object_moveit]: https://github.com/JenniferBuehler/gazebo-pkgs/tree/master/object_moveit
[Object.msg]: https://github.com/JenniferBuehler/gazebo-pkgs/blob/master/object_msgs/msg/Object.msg
[ObjectInfo.srv]: https://github.com/JenniferBuehler/gazebo-pkgs/blob/master/object_msgs/srv/ObjectInvo.srv
[RecognizedObject.msg]: http://docs.ros.org/jade/api/object_recognition_msgs/html/msg/RecognizedObject.html
[object_recognition_msgs]: http://wiki.ros.org/object_recognition_msgs
[CollisionObject.msg]: http://docs.ros.org/jade/api/moveit_msgs/html/msg/CollisionObject.html
[object_msgs]: https://github.com/JenniferBuehler/gazebo-pkgs/tree/master/object_msgs
[gazebo_ros]: http://wiki.ros.org/gazebo_ros
