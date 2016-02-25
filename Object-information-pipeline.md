The recognition of objects when working with Gazebo is handled by two nodes.
There is a dataflow of object information between those nodes, which are explained
in the following.
Particular notion is given to ROS parameters required to connect the data flow.

[[https://github.com/JenniferBuehler/gazebo-pkgs/wiki/images/ObjectDataflowGazebo.png|Gazebo]]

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

**Node 2. Fake object recognition**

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


[gazebo_state_plugins]: https://github.com/JenniferBuehler/gazebo-pkgs/tree/master/gazebo_state_plugins 
[object_moveit]: https://github.com/JenniferBuehler/gazebo-pkgs/tree/master/object_moveit
[Object.msg]: https://github.com/JenniferBuehler/gazebo-pkgs/blob/master/object_msgs/msg/Object.msg
[ObjectInfo.srv]: https://github.com/JenniferBuehler/gazebo-pkgs/blob/master/object_msgs/srv/ObjectInvo.srv
[RecognizedObject.msg]: http://docs.ros.org/jade/api/object_recognition_msgs/html/msg/RecognizedObject.html
[object_recognition_msgs]: http://wiki.ros.org/object_recognition_msgs
[CollisionObject.msg]: http://docs.ros.org/jade/api/moveit_msgs/html/msg/CollisionObject.html
[object_msgs]: https://github.com/JenniferBuehler/gazebo-pkgs/tree/master/object_msgs
[gazebo_ros]: http://wiki.ros.org/gazebo_ros
