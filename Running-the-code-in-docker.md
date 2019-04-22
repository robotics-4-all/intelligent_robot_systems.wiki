I wrote a DOCKERFILE to run the code in a docker container. I followed the installation procedure described in the documentation folder. I am posting it here in case somebody finds it useful. 

```
FROM ros:indigo-ros-core as base

RUN apt-get update && apt-get install -y --no-install-recommends \
    git \
    mercurial \
    ros-indigo-map-server \
    python-pip \
    libffi-dev \
    gfortran \
    libopenblas-dev \
    liblapack-dev \
    libqt4-dev \
    curl \
    build-essential \
    && rm -rf /var/lib/apt/lists/*

RUN curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py \
    && python get-pip.py \
    && rm -rf ./get-pip.py

RUN pip install cython cffi scikit-image --ignore-installed six \
    && easy_install scipy

SHELL ["/bin/bash", "-c"]

# Create a catkin repository
ENV CATKIN_WS=/root/catkin_ws
ENV ROS_ENV "/opt/ros/$ROS_DISTRO/setup.bash"
WORKDIR $CATKIN_WS/src
RUN source $ROS_ENV; catkin_init_workspace

# Clone the STDR Simulator
RUN git clone -b autonomous_systems https://github.com/stdr-simulator-ros-pkg/stdr_simulator.git
# Clone the Intelligent Robotic System's repository
RUN git clone https://github.com/etsardou/intelligent_robot_systems_2016.git

# Build the packages
ENV TERM xterm
RUN apt-get update \
    && apt-get install -y xorg \
    && rosdep install -n --from-paths ~/catkin_ws/src/ --ignore-src --rosdistro $ROS_DISTRO -y --as-root apt:false

WORKDIR $CATKIN_WS
RUN source $ROS_ENV; catkin_make -j1
WORKDIR $CATKIN_WS/src/intelligent_robot_systems_2016/art_autonomous_exploration/src
RUN make

ENV CATKIN_ENV ~/catkin_ws/devel/setup.bash
RUN echo source $CATKIN_ENV >> /etc/bash.bashrc

CMD bash -c "source $ROS_ENV; \
             source $CATKIN_ENV; \
             roslaunch stdr_gui stdr_gui.launch \
             & roslaunch art_autonomous_exploration everything.launch"

```

To see the ros follow a tutorial like https://cntnr.io/running-guis-with-docker-on-mac-os-x-a14df6a76efc