# Reading List

Below is a list of things you should read up about

## Git(hub)

While the stuff below is important, it won't matter if you can't push your code to this repository. If you are new to Git and Github (which you can just think of as Git running on the cloud, with some administrative stuff) please read up about it. You can start with this [beginner's guide on Git](https://rogerdudler.github.io/git-guide/)

## ROS 2

We use Python with the ROS2 library, which is not a simple library. Please read the [ROS2 Documentation](https://docs.ros.org/en/humble/index.html) and follow the tutorials. If you need help, consider asking your peers first. It's an easy way to start talking to your teammates, because that is very important if we want to win. Before continuing with anything in this Software team, I really need you to understand ROS 2, and of course have a decent grasp on Python.

## Python Modules

While most people can learn Python, or already know it decently well, not many have used it to this extent. ROS 2 has a strong sense of organization, and all scripts are organized into packages and modules. If you are unfamiliar with this concept, start with this [guide on Python Modules](https://realpython.com/python-modules-packages/).

## Competition Guidebook
NASA has a lengthy and comprehensive guide book for this competition. It contains exact(ish) details on what we can and cannot do, and how exactly we will be graded. Do keep in mind that this competition is far more than just a robotics competition. Details on outreach, systems engineering, etc. are included. [Here is a link to the latest version.](https://www.nasa.gov/wp-content/uploads/2023/09/a-lunabotics-2024-guidebook-draft-ver-2.0-09.12.2023.pdf)

## Writing Documentation

It is not a strict requirement, but I do greatly appreciate if you wrote documentation for code that you wrote, especially if some of the code is not yours (which is fine). This is a good [guide for writing documentation](https://realpython.com/documenting-python-code/).

## Writing Unit Tests

If you know how to write good unit tests, please do so. If not, don't worry too much about it. If you are curious about these, here is yet another [guide for the unit testing library](https://docs.pytest.org/en/7.1.x/getting-started.html) we are using.

# Advanced Reading List

The stuff below are very important for our success in this year's competition. If you can understand them, *please let me know*. This is literally top-3 university level stuff.

1. [ROS 2 Navigation](https://navigation.ros.org/index.html) for pathfinding
2. [Kalman Filters](https://github.com/rlabbe/Kalman-and-Bayesian-Filters-in-Python) very widely used algorithm for filtering sensor data
3. [RealSense](https://dev.intelrealsense.com/docs/ros-wrapper) cameras that we use for identifying obstacles
4. [YOLOX](https://github.com/Ar-Ray-code/YOLOX-ROS), a robust library for identifying and tagging objects

# Minor Reading List

The stuff below is less important, but good to know

1. [Markdown Guide](https://www.markdownguide.org/). Markdown is used for writing pages like these and is super simple
6. [Local Gitignore](https://stackoverflow.com/questions/49305201/gitignore-only-on-local). You should use this so as not to push files to the repository that you think other people don't need. Ordinarily, people would modify the `.gitignore`, but I don't want you to do that