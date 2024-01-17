![lunabot](https://github.com/utahrobotics/lunadev-2024/assets/38180553/ad017c98-7aff-4862-b8f5-6d631f29728f)

# Legend
1. Clouds - Ideas that have not been thoroughly designed due to lack of direction or strong dependence on information that will appear some time in the future.
2. Hexagons - References/Connections to physical components where a direct software representation does not exist. There is an actual camera node but there is not a wheels node. We use a generic serial node to communicate with the wheels, so that component is a hexagon.
3. Dashed line - A wireless connection. Label indicates communication protocol

# Explanation
`Lunabot` is the launch file, which carries special meaning in `ROS` but here it is just a Rust program that initializes and runs all the nodes in `main`. No nodes are initialized by other nodes.