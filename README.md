# My Robot Controller

This project contains a small set of ROS 2 Python nodes built around `turtlesim`. The main script is `turtle_controller.py`, which keeps the turtle moving while turning away before it reaches the walls of the simulator window.

## Project Purpose

The folder demonstrates core ROS 2 concepts with simple Python examples:

- creating a basic ROS 2 node
- publishing velocity commands to the turtle
- subscribing to pose data from `turtlesim`
- building a feedback controller that reacts to sensor/state information

The most important behavior is in `turtle_controller.py`. That node listens to the turtle pose on `/turtle1/pose` and publishes motion commands on `/turtle1/cmd_vel`. When the turtle gets close to the borders, it starts turning instead of continuing straight, which helps prevent it from touching the wall.

## Folder Contents

```text
my_robot_controller/
|-- __init__.py
|-- draw_circle.py
|-- first_node.py
|-- pose_subscriber.py
|-- turtle_controller.py
|-- requirements.txt
`-- docs/
    |-- images/
    |   `-- rqt_graph.svg
    `-- videos/
        `-- 14-24-33.mp4
```

## File-by-File Explanation

### `turtle_controller.py`

Main ROS 2 controller node.

What it does:

- creates a subscriber to `/turtle1/pose` using `turtlesim.msg.Pose`
- creates a publisher to `/turtle1/cmd_vel` using `geometry_msgs.msg.Twist`
- checks the turtle position every time a new pose message arrives
- drives straight when the turtle is safely inside the window
- turns when the turtle moves near the boundary

Control logic:

- if `x > 9.0` or `x < 2.0` or `y > 9.0` or `y < 2.0`
  - set `linear.x = 1.0`
  - set `angular.z = 0.9`
- otherwise
  - set `linear.x = 5.0`
  - set `angular.z = 0.0`

Functionality summary:

- `linear.x = 5.0` makes the turtle move forward quickly in open space
- `angular.z = 0.9` makes the turtle rotate when it gets too close to a wall
- this creates a simple wall-avoidance behavior based on the turtle pose

### `draw_circle.py`

Publisher example node that continuously sends velocity commands so the turtle moves in a circle.

What it does:

- creates a timer that runs every `0.5` seconds
- publishes a `Twist` message on `/turtle1/cmd_vel`
- sets forward velocity and angular velocity together

Result:

- the turtle follows a circular path in `turtlesim`

### `pose_subscriber.py`

Subscriber example node for reading live turtle position.

What it does:

- subscribes to `/turtle1/pose`
- receives `Pose` messages from `turtlesim`
- prints the current `(x, y)` position to the ROS 2 log

Result:

- useful for understanding how subscriber callbacks work
- helpful for debugging movement and boundary behavior

### `first_node.py`

Introductory ROS 2 node example.

What it does:

- creates a node named `Node1`
- runs a timer once per second
- logs `Hello 0`, `Hello 1`, `Hello 2`, and so on

Result:

- demonstrates ROS 2 node creation, timers, and logging

### `__init__.py`

Empty package marker file.

What it does:

- allows the folder to behave like a Python package
- makes imports and packaging cleaner if the project is expanded later

### `requirements.txt`

Dependency reference file for the Python and ROS 2 packages used by the scripts.

Important note:

- packages such as `rclpy`, `geometry_msgs`, and `turtlesim` are usually installed through your ROS 2 distribution, not from normal PyPI-only workflows

### `docs/images/rqt_graph.svg`

A project-local ROS 2 communication diagram based on the rqt graph you provided.

What it shows:

- `turtle_controller` subscribes to `/turtle1/pose`
- `turtle_controller` publishes to `/turtle1/cmd_vel`
- `turtlesim` provides pose updates and consumes velocity commands

### `docs/videos/14-24-33.mp4`

Screen recording added from your provided file.

Purpose:

- shows the project in action
- can be shared together with the README as part of documentation or submission material

## How The Main Controller Avoids The Wall

The `turtle_controller` node uses pose feedback instead of blindly sending commands.

Step-by-step:

1. `turtlesim` publishes the current turtle position on `/turtle1/pose`.
2. `turtle_controller` receives that `Pose` message in `pose_callback`.
3. The callback checks whether the turtle is near the edges of the simulator window.
4. If the turtle is near a border, the node reduces forward speed and adds angular velocity.
5. If the turtle is in a safe area, the node sends a straight, faster movement command.

Because the node reacts to the latest pose data, this is a simple closed-loop controller.

## ROS 2 Topic Communication

In ROS 2, nodes communicate by exchanging messages over topics.

For this project:

- `/turtlesim` publishes the turtle pose on `/turtle1/pose`
- `/turtle_controller` subscribes to `/turtle1/pose`
- `/turtle_controller` publishes `Twist` commands on `/turtle1/cmd_vel`
- `/turtlesim` subscribes to `/turtle1/cmd_vel`

This means:

- `Pose` messages carry the turtle's current state
- `Twist` messages carry motion commands
- the controller uses the pose topic as input and the velocity topic as output

This is a standard ROS 2 feedback loop:

`state -> controller -> command -> simulator -> new state`

## rqt Graph

The following diagram represents the node/topic flow from your rqt graph:

![ROS 2 rqt graph](docs/images/rqt_graph.svg)

Communication explanation:

- the arrow from `turtle_controller` to `turtlesim` through `/turtle1/cmd_vel` means the controller is publishing motion commands
- the arrow from `turtlesim` back to `turtle_controller` through `/turtle1/pose` means the simulator is publishing pose data
- together they form a loop where the controller continuously observes and reacts

## Screen Recording

Project recording:

- [Open the screen recording](docs/videos/14-24-33.mp4)

If you view this repository in an environment that supports embedded video, you can also use the file above as a project demo asset.

## Requirements

Core dependencies used by the code:

- Python 3
- ROS 2
- `rclpy`
- `geometry_msgs`
- `turtlesim`

Typical ROS 2 packages you need installed on the system:

- `ros-<distro>-rclpy`
- `ros-<distro>-geometry-msgs`
- `ros-<distro>-turtlesim`

Replace `<distro>` with your ROS 2 version such as `humble`, `iron`, or `jazzy`.

## How To Run

Start `turtlesim`:

```bash
ros2 run turtlesim turtlesim_node
```

Run the main controller:

```bash
python turtle_controller.py
```

Other example scripts:

```bash
python first_node.py
python draw_circle.py
python pose_subscriber.py
```

If your ROS 2 environment is not already loaded, source it first in your terminal.

## Notes And Observations

- `draw_circle.py` contains a typo in the shebang line: `evn` should be `env`
- the class name `TurtleControllNode` in `turtle_controller.py` likely intends `TurtleControlNode`
- the current controller uses simple threshold-based avoidance rather than distance prediction or path planning
- `__pycache__` contains generated bytecode files and is not part of the hand-written source code

## Summary

This directory is a compact ROS 2 learning project. It shows how to create nodes, publish and subscribe to topics, and build a simple reactive turtle controller. The main script prevents the turtle from reaching the wall by reading live pose data and changing motion commands before collision with the boundary.
