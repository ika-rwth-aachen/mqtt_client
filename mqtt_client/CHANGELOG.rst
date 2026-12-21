^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Changelog for package mqtt_client
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

2.5.3 (2026-12-21)
------------------
* Merge pull request `#109 <https://github.com/ika-rwth-aachen/mqtt_client/issues/109>`_ from ika-rwth-aachen/update-jazzy-base-image
  Update ROS2 Jazzy base image and Helm chart version
* Merge pull request `#108 <https://github.com/ika-rwth-aachen/mqtt_client/issues/108>`_ from ika-rwth-aachen/add-helm-oci-workflow
  Add Helm chart and OCI workflow
* Contributors: Lukas Zanger

2.5.2 (2026-10-31)
------------------
* Fix ROS-to-MQTT JSON decoding of message constants (`#106 <https://github.com/ika-rwth-aachen/mqtt_client/issues/106>`_)
* Contributors: Lennart Reiher

2.5.1 (2026-10-23)
------------------
* Merge pull request `#104 <https://github.com/ika-rwth-aachen/mqtt_client/issues/104>`_ from JakubHazik/fix/json-cdr-string-null-terminator
* Merge pull request `#103 <https://github.com/ika-rwth-aachen/mqtt_client/issues/103>`_ from ika-rwth-aachen/fix/docs-duplicate-declarations
* Merge pull request `#102 <https://github.com/ika-rwth-aachen/mqtt_client/issues/102>`_ from ika-rwth-aachen/fix-ci
  Fix CI by disabling docker-ros on external PRs and allowing C++20 for Rolling
* Merge pull request `#101 <https://github.com/ika-rwth-aachen/mqtt_client/issues/101>`_ from Eternal-Robotics/fix/shutdown-crash
  Fix crash on shutdown while MQTT messages arrive
* Contributors: Lennart Reiher

2.5.0 (2026-07-22)
------------------
* Merge pull request `#95 <https://github.com/ika-rwth-aachen/mqtt_client/issues/95>`_ from Pumpkin-Engineering/json-message-bridge
  JSON message bridging

2.4.2 (2026-07-06)
------------------
* Merge pull request `#96 <https://github.com/ika-rwth-aachen/mqtt_client/issues/96>`_ from Eternal-Robotics/eternal/v2.4.1
* Merge pull request `#93 <https://github.com/ika-rwth-aachen/mqtt_client/issues/93>`_ from nim65s/main
* Merge pull request `#94 <https://github.com/ika-rwth-aachen/mqtt_client/issues/94>`_ from nim65s/ament_target_dependencies
* Merge pull request `#91 <https://github.com/ika-rwth-aachen/mqtt_client/issues/91>`_ from martfra/main
* Merge pull request `#89 <https://github.com/ika-rwth-aachen/mqtt_client/issues/89>`_ from zouri/main

2.4.1 (2025-08-18)
------------------
* Merge pull request `#87 <https://github.com/ika-rwth-aachen/mqtt_client/issues/87>`_ from martfra/main
  Add Parameter to Disable Verification of Server Certificate
* Contributors: Lennart Reiher

2.4.0 (2025-06-18)
------------------
* Merge pull request `#83 <https://github.com/ika-rwth-aachen/mqtt_client/issues/83>`_ from ika-rwth-aachen/codex/deprecate-ros-1-and-prepare-ros-2-for-kilted-release
  Drop ROS 1 support; add ROS 2 Kilted
* Merge branch 'main' into codex/deprecate-ros-1-and-prepare-ros-2-for-kilted-release
* Merge pull request `#84 <https://github.com/ika-rwth-aachen/mqtt_client/issues/84>`_ from ika-rwth-aachen/codex/finde-codeprobleme-und-verbesserungsvorschläge
  Fix typos and Int64 handling, add test
* Merge pull request `#46 <https://github.com/ika-rwth-aachen/mqtt_client/issues/46>`_ from prbelarmino/main
  Update CMakeLists file to run on a raspbian buster system
* Contributors: Lennart Reiher

2.3.0 (2024-05-30)
------------------
* Merge pull request `#61 <https://github.com/ika-rwth-aachen/mqtt_client/issues/61>`_ from Chance-Maritime-Technologies/dev-explicitTypes
  Added the ability to explicitly set type names and some QoS settings
* Merge remote-tracking branch 'upstream/main' into dev-explicitTypes
* Merge pull request `#63 <https://github.com/ika-rwth-aachen/mqtt_client/issues/63>`_ from tecnalia-medical-robotics/system-fmt
  Use system version of libfmt instead of rosfmt vendored one on ROS 1
* Merge pull request `#60 <https://github.com/ika-rwth-aachen/mqtt_client/issues/60>`_ from ika-rwth-aachen/feature/nodename_in_params_file
  Modify ROS2 node name in params files
* Merge pull request `#58 <https://github.com/ika-rwth-aachen/mqtt_client/issues/58>`_ from ika-rwth-aachen/feature/configure_node_name
  Make ROS/ROS2 node name configurable via launch file
* Contributors: JayHerpin, Lennart Reiher

2.2.1 (2024-03-19)
------------------
* Merge pull request #50 from babakc/main
  Amend AWS IoT CLI command in collect the correct endpoint
* Contributors: Lennart Reiher

2.2.0 (2023-11-29)
------------------
* Merge pull request `#35 <https://github.com/ika-rwth-aachen/mqtt_client/issues/35>`_ from mvccogo/main
  Dynamic registration of topics
* Merge pull request `#36 <https://github.com/ika-rwth-aachen/mqtt_client/issues/36>`_ from ika-rwth-aachen/fix/ros1-latencies
  Fix bug in ros1 latency deserialization
* Contributors: Lennart Reiher, Matheus V. C. Cogo, mvccogo

2.1.0 (2023-09-18)
------------------
* Merge pull request #31 from ika-rwth-aachen/features/ros2-component
  ROS2 Component
* Merge pull request #30 from oxin-ros/ros2-add-multiple-topics
  ROS 2: add multiple topics
* Merge pull request #28 from oxin-ros/add-ALPN-protocol-support-for-aws
  Add ALPN protocol support for AWS
* Contributors: David B, David Buckman, Lennart Reiher

2.0.1 (2023-06-10)
------------------
* fix unrecognized build type with catkin_make_isolated
  order of statements is somehow revelant; catkin_make_isolated would not detect the build type; build farm jobs were failing; https://build.ros.org/job/Ndev__mqtt_client__ubuntu_focal_amd64/10/console
* Contributors: Lennart Reiher

2.0.0 (2023-06-10)
------------------
* Merge pull request #23 from ika-rwth-aachen/docker-ros
  Integrate docker-ros
* Merge pull request #16 from ika-rwth-aachen/dev/ros2
  Add support for ROS2
* Contributors: Lennart Reiher

1.1.0 (2022-10-13)
------------------
* Merge pull request #6 from ika-rwth-aachen/feature/primitive-msgs
  Support exchange of primitive messages with other MQTT clients
* Contributors: Lennart Reiher

1.0.2 (2022-10-07)
------------------
* Merge pull request #4 from ika-rwth-aachen/improvement/runtime-optimization
  Optimize runtime
* Merge pull request #5 from ika-rwth-aachen/ci
  Set up CI
* Contributors: Lennart Reiher

1.0.1 (2022-08-11)
------------------
* Merge pull request #3 from ika-rwth-aachen/doc/code-api
  Improve Code API Documentation
* Merge pull request #1 from ika-rwth-aachen/improvement/documentation
  Improve documentation
* Contributors: Lennart Reiher
