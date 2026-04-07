# My Robot Controller

This project contains a small set of ROS 2 Python nodes built around `turtlesim`. The main script is `turtle_controller.py`, which keeps the turtle moving while turning away before it reaches the walls of the simulator window.

## Project Purpose

The folder demonstrates core ROS 2 concepts with simple Python examples:

- creating a basic ROS 2 node
- publishing velocity commands to the turtle
- subscribing to pose data from `turtlesim`
- building a feedback controller that reacts to sensor/state information
- calling a ROS 2 service to change the turtle pen color while the node is running

The most important behavior is in `turtle_controller.py`. That node listens to the turtle pose on `/turtle1/pose`, publishes motion commands on `/turtle1/cmd_vel`, and also calls `/turtle1/set_pen` to change drawing color as the turtle crosses a vertical threshold. When the turtle gets close to the borders, it starts turning instead of continuing straight, which helps prevent it from touching the wall.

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
    |   |-- overview.png
    |   |-- result.png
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
- tracks the previous x-position in `previousx_`
- calls the `/turtle1/set_pen` service using `turtlesim.srv.SetPen`
- checks the turtle position every time a new pose message arrives
- drives straight when the turtle is safely inside the window
- turns when the turtle moves near the boundary
- changes pen color when the turtle crosses the center threshold at `x = 5.5`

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
- `previousx_` helps detect when the turtle crosses from one side of the screen to the other
- `/turtle1/set_pen` is called asynchronously to update line color while drawing
- this creates a simple wall-avoidance behavior plus color-based path visualization

Color-changing logic:

- when `pose.x > 5.5` and the previous x-position was on the left side, the pen changes to red
- when `pose.x <= 5.5` and the previous x-position was on the right side, the pen changes to green
- this produces a path where the line color changes depending on which side of the workspace the turtle is drawing in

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

### `docs/images/overview.png`

Project screenshot replacing the earlier screen recording in the documentation.

What it shows:

- the turtle drawing multiple colored trajectories
- the controller reacting while the turtle moves around the workspace
- the enhanced behavior from the updated `turtle_controller.py`

### `docs/images/result.png`

Result image showing the pattern generated by the controller.

What it shows:

- the turtle path produced after the controller has been running
- the visible effect of motion control plus pen management
- the final trajectory shape as a documented output of the project

## How The Main Controller Avoids The Wall

The `turtle_controller` node uses pose feedback instead of blindly sending commands.

Step-by-step:

1. `turtlesim` publishes the current turtle position on `/turtle1/pose`.
2. `turtle_controller` receives that `Pose` message in `pose_callback`.
3. The callback checks whether the turtle is near the edges of the simulator window.
4. If the turtle is near a border, the node reduces forward speed and adds angular velocity.
5. If the turtle is in a safe area, the node sends a straight, faster movement command.

Because the node reacts to the latest pose data, this is a simple closed-loop controller.

## Additional Functionality In The Updated Controller

The updated version of `turtle_controller.py` does more than basic wall avoidance.

New features:

- it stores the previous horizontal position in `previousx_`
- it detects when the turtle crosses the threshold `x = 5.5`
- it creates a client for the `/turtle1/set_pen` service
- it changes the pen color dynamically without stopping the node
- it sends the service request asynchronously and handles completion in a callback

How the color logic works:

1. The node keeps monitoring pose updates from `/turtle1/pose`.
2. If the turtle moves from left to right across `x = 5.5`, the node calls `SetPen` with red values `(255, 0, 0)`.
3. If the turtle moves from right to left across `x = 5.5`, the node calls `SetPen` with green values `(0, 255, 0)`.
4. The line width is set to `3`, so the colored path is easy to see in the simulator.

This means the node now demonstrates two ROS 2 communication patterns at once:

- topic communication for continuous pose and velocity exchange
- service communication for changing pen settings on demand

## ROS 2 Topic Communication

In ROS 2, nodes communicate by exchanging messages over topics.

For this project:

- `/turtlesim` publishes the turtle pose on `/turtle1/pose`
- `/turtle_controller` subscribes to `/turtle1/pose`
- `/turtle_controller` publishes `Twist` commands on `/turtle1/cmd_vel`
- `/turtlesim` subscribes to `/turtle1/cmd_vel`
- `/turtle_controller` also sends service requests to `/turtle1/set_pen`

This means:

- `Pose` messages carry the turtle's current state
- `Twist` messages carry motion commands
- the controller uses the pose topic as input and the velocity topic as output
- the `SetPen` service changes how the turtle draws its path

This is a standard ROS 2 feedback loop:

`state -> controller -> command -> simulator -> new state`

In addition, the service interaction works like this:

`controller detects crossing -> controller calls /turtle1/set_pen -> turtlesim updates pen settings`

## rqt Graph

The following diagram represents the node/topic flow from your rqt graph:

![ROS 2 rqt graph](docs/images/rqt_graph.svg)

Communication explanation:

- the arrow from `turtle_controller` to `turtlesim` through `/turtle1/cmd_vel` means the controller is publishing motion commands
- the arrow from `turtlesim` back to `turtle_controller` through `/turtle1/pose` means the simulator is publishing pose data
- together they form a loop where the controller continuously observes and reacts
- the code also communicates with the `/turtle1/set_pen` service even though that request/response flow is not shown in the topic-only graph

## Screenshots

Updated project screenshot:

![Controller overview](docs/images/overview.png)

Result of the enhanced `turtle_controller.py` behavior:

![Controller result](docs/images/result.png)

## Requirements

Core dependencies used by the code:

- Python 3
- ROS 2
- `rclpy`
- `geometry_msgs`
- `turtlesim`
- `functools` from the Python standard library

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
- a new client is created inside `call_set_pen_service` each time the threshold is crossed; this works, though a reusable client created in `__init__` would usually be more efficient
- `__pycache__` contains generated bytecode files and is not part of the hand-written source code

## Summary

This directory is a compact ROS 2 learning project. It shows how to create nodes, publish and subscribe to topics, call services, and build a simple reactive turtle controller. The main script prevents the turtle from reaching the wall, changes pen color when crossing a position threshold, and produces a visual path that makes the controller behavior easy to observe.
