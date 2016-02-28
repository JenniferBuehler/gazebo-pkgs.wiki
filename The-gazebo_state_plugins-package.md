The package [gazebo_state_plugins][gazebo_state_plugins] contains a collection of Gazebo
"World" plugins which can be used to share information about the World in Gazebo with other
ROS nodes.

The package [gazebo_world_plugin_loader][gazebo_world_plugin_loader_wiki] can be used to 
to load the world plugins, alternatively to specifying the plugins to be loaded in the Gazebo world file.

The package [gazebo_state_plugins][gazebo_state_plugins] offers the "Gazebo object information service".
Please refer to [the wiki about the object information pipeline][object_info_wiki]
for more details about this plugin and how it works together with the "fake object recognizer"
which you can find in package [gazebo_test_toosl][gazebo_test_tools].

[gazebo_test_tools]: https://github.com/JenniferBuehler/gazebo-pkgs/tree/master/gazebo_test_tools
[gazebo_state_plugins]: https://github.com/JenniferBuehler/gazebo-pkgs/tree/master/gazebo_state_plugins
[gazebo_grasp_plugin]: https://github.com/JenniferBuehler/gazebo-pkgs/tree/master/gazebo_grasp_plugin
[gazebo_world_plugin_loader]: https://github.com/JenniferBuehler/gazebo-pkgs/tree/master/gazebo_world_plugin_loader
[gazebo_world_plugin_loader_wiki]: https://github.com/JenniferBuehler/gazebo-pkgs/wiki/Gazebo-world-plugins
[object_info_wiki]: https://github.com/JenniferBuehler/gazebo-pkgs/wiki/Object-information-and-recognition
