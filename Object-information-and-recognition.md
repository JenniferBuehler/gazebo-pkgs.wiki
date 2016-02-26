The recognition of objects when working with Gazebo is handled by two nodes.
There is a dataflow of object information between those nodes, which is explained
in the following.

[[https://github.com/JenniferBuehler/gazebo-pkgs/wiki/images/ObjectDataflowGazebo.png|ObjectDataflow]]

**Gazebo object information service**

The "Gazebo object information service" is a Gazebo *world* plugin provided in the library
*libgazebo_object_info.so*, which is included in the package [gazebo_state_plugins][gazebo_state_plugins]
(see also [the world plugins wiki page][world_plugins]).
It provides a ROS service which can be used to request object information.

Check the following ROS parameters which are set by *gazebo_state_plugins/launch/plugin_loader.launch*:

``rosed gazebo_state_plugins GazeboObjectInfo.yaml``

* Pay attention to the topic set in the parameter *request_object_service*, as you will
    need to use the same for the fake object recognition described below. 
* *publish_world_objects* should be set to false, because in the configuration as in the
    figure above, we are publishing the information
    from our fake object recognition. Setting this option to true should only be used for test purposes.
    When false, the setting of *world_objects_topic* will be ignored.
* *objects_frame_id* should be "world", or whatever else is set to be Gazebos top-level world frame.

**Fake object recognition**

The "fake object recognition" can be used to simulate
recognition of objects in the scene.
For each object recognized, it will send out an [object_msgs/Object][Object.msg]
message (to be found in repository [general-message-pkgs][general-message-pkgs])
which can be received by any other node which processes recognized objects.

The "fake" recognition of selected objects is achieved by
querying the Gazebo object information service to
retrieve the most recent state of the object, before it is
then published as [object_msgs/Object][Object.msg].     
The fake object recognition node can be instructed to either

* continuously repeat the publishing of the *most recent* information read from Gazebo, or
* only recognize the object once each time the fake object recognition service (type *gazebo_test_tools/RecognizeGazeboObject.srv*) is called.

The fake object recognition node is launched with
*gazebo_test_tools/launch/fake_object_recognizer.launch*.

To add an object to be reconized, the following command has to
be sent to the fake object recognition:

``rosrun gazebo_test_tools fake_object_recognizer_cmd <object name> <repeat>``

where ``<repeat>`` is 0 or 1 and triggers the repeated, or once-only object
recognition action.    
*Note:* Given that the object is expected to move (e.g. after it has been
picked up by the robot), it is better to have repeat on true and
keep re-publishing the objects most recent state in Gazebo,
so that other nodes always have the most recent information. However, this
does not model reality very well, as in reality objects are not continusously
recognized, e.g. sometimes they cannot be seen. However it is good for test
purposes if another nodes always needs to know the most recent object state.

Parameters for the fake object recognizer can be set in

``rosed gazebo_test_tools FakeObjectRecognizer.yaml``

or whichever other YAML file you decide to use in place of this default.

* *recognize_object_service* is the service provided by this node and
    which is used by the command ``rosrun gazebo_test_tools fake_object_recognizer_cmd``.
* *request_object_service* has to be the same as
    in the Gazebo object information service.

*Important*   
The fake object recognition only sends out the geometry of the object
along with the *Object.msg* the **first time** the object is detected.
Receiving nodes should remember the geometry, as all follow-up messages
will only contain the current object *pose*.
This means that only nodes which were already subscribed to */gazebo_objects* at
the time the object recognition was triggered will have
received the geometry.     
The implementation of the fake object recogniser can still be improved to send out
the geometry of all recognised objects for all new subscribers. However because the
fake object recogniser is only a test tool at this stage, this is not of immediate priority.



**Additional info**

The Gazebo object information service also offers
the functionality to publish *all* gazebo objects such that it continuously sends
out *Object.msg* messages directly, without the
"detour" around the fake object recognition. But we want more control, in that we
want it to use *only* the objects which we have explicitly set
as "recognized", and *only* for the duration as they have been set to be "recognized".
This more closely mimicks the behaviour of a real object recognition system.


### Testing with the example Jaco hand

The following describes how to test the pipeline using the example robot consisting
of a Jaco arm mounted on a table. You can obtain the packages from the repository [jaco-arm-pkgs][jaco-arm-pkgs].

**Step 1. Load required parameters for object information service and fake object recognition**

``roslaunch gazebo_test_tools gazebo_fake_object_recognition.launch``

This sets the required ROS parameters for loading the Gazebo "World plugin" (see also
[this wiki page][world_plugins]), which will be needed as soon as Gazebo is launched.

**Step 2. Launch the Jaco arm in Gazebo**

In a new terminal, launch the robot with the following launch file:

``roslaunch jaco_on_table jaco_on_table_gazebo_controlled.launch``

**Step 3. Spawn a cube**

Spawn a cube named "cube1" into the gazebo world, and 
drop it at height *z=1* so that it falls on the table.
If the robot moved away from the origin, change the x
and y coordinates slightly.

Open a new terminal and spawn the cube:

``rosrun gazebo_test_tools cube_spawner cube1 0 0 1``

This test spawner takes as agruments:

* the name of the cube which you must use later to refer to it
* The x,y,z coordinates where to spawn the cube

The cube should now have ended up on the table:

[[https://github.com/JenniferBuehler/gazebo-pkgs/wiki/images/JacoGazeboCube.png|Gazebo]]

**Step 4. Test gazebo object information service**

Lets now test if the Gazebo object information service is working.

You may use the same terminal which you just used to spawn the cube:

``rosrun gazebo_state_plugins gazebo_request_object_info cube1``

Details about the cube should be printed.

**Step 5. "Recognize" the cube**

Now that you know the Gazebo object information service is working, lets try
to "recognize" the cube with the fake object recognizer,
and set it to continuously publish information about the recognized object,
until we tell the fake object recognizer to stop
recognizing it.

You can start the fake object recognition for "cube1" with the following command.
You may use the same terminal you used to spawn the cube:

``rosrun gazebo_test_tools fake_object_recognizer_cmd cube1 1``

The last parameter (1="true") sets the fake object recognizer to
repeatedly publish the most recent object information.

This should print no errors. Now, see if the messages are being published (print only 5):

``rostopic echo -n 5 /gazebo_objects``

Note that only the object pose is included in the messages, as only the first
message published contained the geometry, and we have missed that first message.
This is explained with the node description above.

Now, stop the object recognition (simulate that the robot cannot see the object
any more):

``rosrun gazebo_test_tools fake_object_recognizer_cmd cube1 0``

The 0 stands for "false" and switches off the object recognition for this object.
Now, try again to receive messages:

``rostopic echo /gazebo_objects``

Now, no messages should be printed any more. Exit with Ctrl+C.

**Step 6 [optional]. Test it with MoveIt!**

The repository [moveit-pkgs][moveit-pkgs] includes a tutorial to test the pipeline
with MoveIt!. See the tutorial on [this wiki page][moveit-pkgs-object-info] if you
would like to try it out.

[gazebo_state_plugins]: https://github.com/JenniferBuehler/gazebo-pkgs/tree/master/gazebo_state_plugins 
[Object.msg]: https://github.com/JenniferBuehler/general-message-pkgs/blob/master/object_msgs/msg/Object.msg
[ObjectInfo.srv]: https://github.com/JenniferBuehler/general-message-pkgs/blob/master/object_msgs/srv/ObjectInvo.srv
[RecognizedObject.msg]: http://docs.ros.org/jade/api/object_recognition_msgs/html/msg/RecognizedObject.html
[object_recognition_msgs]: http://wiki.ros.org/object_recognition_msgs
[CollisionObject.msg]: http://docs.ros.org/jade/api/moveit_msgs/html/msg/CollisionObject.html
[object_msgs]: https://github.com/JenniferBuehler/general-message-pkgs/tree/master/object_msgs
[gazebo_ros]: http://wiki.ros.org/gazebo_ros
[world_plugins]: https://github.com/JenniferBuehler/gazebo-pkgs/wiki/Gazebo-world-plugins
[general-message-pkgs]: https://github.com/JenniferBuehler/general-message-pkgs
[jaco-arm-pkgs]: https://github.com/JenniferBuehler/jaco-arm-pkgs
[moveit-pkgs]: https://github.com/JenniferBuehler/moveit-pkgs/
[moveit-pkgs-object-info]: https://github.com/JenniferBuehler/moveit-pkgs/wiki/Object-information-pipeline
