---
marp: true
theme: default
header: "__ROS 2 Overview Introduction__"
footer: "[fujitatomoya@github](https://github.com/fujitatomoya) / [tomoyafujita@linkedin](https://www.linkedin.com/in/tomoya-fujita-5bb656b6/)"
paginate: true
---

# ROS 2 Overview Introduction

<!---
This deck is for beginners and junior developers. No ROS experience is expected.
The first half explains what ROS is and how the community works, the second half walks through the concepts and the features.
--->

---

<style scoped>
section { font-size: 24px; }
</style>

![bg right:40% 80%](./images/ros2_logo.jpeg)

# Agenda

1. What is ROS? Why ROS?
2. Community / Governance
3. Official Documentation
4. Distributions
5. Architecture / Design
6. Basic Concepts
7. Samples / Demos
8. Remarkable Features
9. What's New in Latest Distribution?
10. 3rd Party Packages
11. What's Next

<!---
Part 1 to 4 is "what is this project and where do I start".
Part 5 to 7 is "how does it work".
Part 8 to 11 is "what can it do for my robot".
--->

---

<style scoped>
section { font-size: 26px; }
</style>

![bg right:30% 80%](./images/ros2_logo.jpeg)

# What is ROS?

**ROS (Robot Operating System)** is an open-source ecosystem that provides the framework, tools, and libraries for building, deploying, running, and maintaining robotic applications.

- Despite its name, ROS is **not an operating system**.
- It runs on top of Linux, Windows and macOS.
- It is a set of libraries and tools that let many programs work together as one robot.

see [About ROS](https://docs.ros.org/en/rolling/About-ROS.html) for more details.

<!---
The most common misunderstanding from beginners: ROS does not replace Linux.
Think of it as the "middleware plus SDK plus tools plus community" for robots.
--->

---

# What Problem does ROS Solve?

A robot is not one program. It is **many programs** such as drivers, perception, planning, control and user interface.

- Without ROS, every team re-invents messaging, data formats, logging, recording and visualization.
- With ROS, we write only **our part** and reuse the rest.
- Standard interfaces (e.g. `sensor_msgs/Image`, `geometry_msgs/Twist`) let any camera driver work with any detector.
- C++ and Python programs talk to each other in the same system.

<!---
A concrete example helps here: a camera vendor ships a ROS 2 driver, a university ships a detector, Nav2 ships the navigation.
None of them knows each other, but they work together because they agree on the message types.
--->

---

<style scoped>
section { font-size: 27px; }
</style>

# Why use Open Source?

- **Network Effects / Feedback Circles**
  - Value increases based on size of use cases
  - Bigger community, more ideas, variety of experience and skills
  - API / Interface, Collaboration / Presence
- **Open Source is the new "Standard"**
  - Linux is the "standard" Operating System
- **Cost Effective**
  - Too much software, complexity to develop
  - 80% of software in consumer products is Open Source?
  - Only specific part of product is "differentiating"

<!---
From my ROSCon JP 2022 keynote: https://roscon.ros.org/jp/2022/presentations/1a.pdf
The point for a company: nobody sells the middleware, so share the cost of it and compete above it.
--->

---

# Why use ROS?

***ROS is the Eco-System for Robotics / Robots***

![w:1050](./images/ros_equation.png)

<!---
This equation is the official one-line explanation of ROS.
The next slide explains each of the four boxes.
--->

---

<style scoped>
section { font-size: 26px; }
table { font-size: 22px; }
</style>

# ROS = Plumbing + Tools + Capabilities + Ecosystem

| | What it is | Examples |
| :--- | :--- | :--- |
| **Plumbing** ([Framework](https://docs.ros.org/en/rolling/ROS-Framework.html)) | Communication between the parts of a robot | nodes, topics, services, actions, parameters, middleware |
| **[Tools](https://docs.ros.org/en/rolling/Developer-Tools.html)** | Build, test and monitor the robot | `colcon`, `ros2` CLI, launch, rosbag2, RViz, tracing |
| **[Capabilities](https://docs.ros.org/en/rolling/Capabilities.html)** | Ready to use robot functions | Navigation (Nav2), Motion planning (MoveIt), Perception, Simulation (Gazebo) |
| **Ecosystem** | People and packages | thousands of packages, ROSCon, working groups, Q&A sites |

<!---
This deck mostly covers the plumbing and the tools, because that is what the ROS 2 core team maintains.
Capabilities are separate projects built on top of the plumbing.
--->

---

# ROS 1 to ROS 2: Why the Rewrite?

- ROS 1 (2007) was built for a single research robot in a lab network.
- Industry needed what ROS 1 could not give:
  - Real-time capable, embedded and microcontroller support
  - Security (authentication, encryption, access control)
  - Multi-robot, lossy and multi-platform networking
  - Standards-based middleware, pluggable RMW
  - Production quality: lifecycle nodes, QoS, Windows / macOS / RHEL
- ROS 1 reached End of Life in May 2025. **Today, ROS means ROS 2.**

<!---
See https://design.ros2.org/articles/why_ros2.html
If you find a tutorial using roscore, rosrun or catkin, it is ROS 1 and it is outdated.
--->

---

![bg 88%](./images/ros_in_numbers_2026.png)

<!---
Numbers from "The State of ROS" (ROS Project Update) at ROSCon 2026 Toronto, September 23rd 2026.
https://vimeo.com/1233908511
From the same talk: the total was about 1.43 billion downloads in 2025, and already 1.75 billion in 2026 at the time of the talk.
The package counts are the packages released into each distribution. Lyrical was only four months old at that time and keeps growing.
Live metrics: https://metrics.ros.org and https://docs.ros.org/en/rolling/The-ROS2-Project/Metrics.html
--->

---

![bg right:30% fit](./images/OSRA_logo.png)

# Community / Governance

## [Open Source Robotics Alliance](https://osralliance.org/)

is an initiative of the OSRF to organize and strengthen project governance and community involvement. The OSRA is a mixed membership and meritocratic model, following other successful foundations for open-source projects.

OSRA governs **ROS, Gazebo, Open-RMF, Infrastructure and ros-controls** since 2024.

<!---
Nobody "owns" ROS as a company product. It is a community asset, governed in the open.
OSRF is the non-profit foundation, OSRA is the alliance where members fund and steer the projects.
--->

---

![bg 85%](./images/osra_governance.png)

<!---
Read it from the top:
OSRF (foundation) created OSRA (alliance).
The Technical Governance Committee (TGC) oversees all the projects and can create Special Interest Groups that span the projects.
Each project has its own Project Management Committee (PMC). The ROS PMC charters the Working Groups.
--->

---

## [ROS Project Management Committee](https://docs.ros.org/en/rolling/The-ROS2-Project/Governance.html#the-ros-project-management-committee-ros-pmc)

The ROS PMC is responsible for the day-to-day operations of the ROS 2 project.

- Project Leader, PMC Members (full voting rights) and Committers
- All of them are chosen on a **meritocratic** basis
- Manage repositories, review and merge the code, make technical decisions
- Weekly meeting, the community members are welcome to observe

See [Current ROS PMC Constituents](https://docs.ros.org/en/rolling/The-ROS2-Project/Governance.html#current-ros-pmc-constituents).

<!---
As of ROSCon 2026: 19 voting members and 14 committers, from many different companies.
Meritocratic means that influence comes from sustained contribution, not from the size of the company.
PMC meeting is every Tuesday 17:00 UTC.
--->

---

<style scoped>
section { font-size: 26px; }
table { font-size: 22px; }
</style>

## [Working Groups](https://docs.ros.org/en/rolling/The-ROS2-Project/Governance.html#working-groups-wgs)

The ROS PMC establishes official Working Groups (WG) to make progress on specific topics. Meetings are held in the open, and **anyone is welcome to participate**.

| Working Group | What it works on |
| :--- | :--- |
| [Client Libraries](https://github.com/openrobotics/osra-policies-and-procedures/blob/main/ros_project_working_group_charter_client_libraries.md) | `rcl`, `rclcpp`, `rclpy`, examples and demos: the user-facing APIs |
| [ROSGraph](https://github.com/openrobotics/osra-policies-and-procedures/blob/main/ros_project_working_group_charter_rosgraph.md) | Tools to reason about the node graph as a whole: declarative interfaces, graph monitoring, launching |
| [Accelerated Memory Transport](https://github.com/openrobotics/osra-policies-and-procedures/blob/main/ros_project_working_group_charter_accelerated_memory_transport.md) | Transport large data (images, point clouds, tensors) without unnecessary copies |

<!---
Each WG has a charter ratified by the ROS PMC with a completion date, and the charter is renewed by the PMC.
So always check the Governance page for the WGs chartered right now.
The Chair must be a ROS PMC member and reports at the PMC meetings.
To join: join the Google Group of the WG to receive the meeting invites, or contact the Chair.
The Client Libraries WG is the best place for a beginner who wants to learn how rclcpp and rclpy are developed.
--->

---

<style scoped>
section { font-size: 25px; }
</style>

## [Physical AI Special Interest Group](https://physical-ai.ros.org/)

A SIG chartered by the **OSRA TGC** (so it spans all the projects, not only ROS), to make ROS the platform of choice for the next generation of AI-powered robots.

Five focus areas:

- **Standardized Interfaces & Messages**: the common language of the ecosystem
- **Data Collection Pipeline**: collect, log, inspect and curate the data
- **Training & Execution Pipeline**: take a trained policy and run it on a robot
- **Reference Platform & Applications**: a physical platform with accessible examples
- **Embodied Agentic AI**: reasoning models orchestrating packages and learned policies

see [ROS Keeps Evolving via Physical AI SIG](https://osralliance.org/2026/08/ros-keeps-evolving-via-physical-ai-sig/) and [ros-physical-ai@github](https://github.com/ros-physical-ai).

<!---
Physical AI means AI models that sense and act in the real world: imitation learning, VLA models, learned policies.
The message of the SIG: use the strengths of ROS together with the tools designed for Physical AI, not one or the other.
The Accelerated Memory Transport WG and rosidl::Buffer in Lyrical are the first results that came out of this activity.
ROSCon 2026 talk: "Physical AI SIG: Enabling the ROS Ecosystem for the Physical AI Era" https://vimeo.com/1233908510
--->

---

## Community Sites

- [ROS 2 Github](https://github.com/ros2): Development, Design, Source code (with CI)
- [Open Robotics Discourse](https://discourse.openrobotics.org/): Discussion / Announcement / Release
- [Robotics Stack Exchange](https://robotics.stackexchange.com/): Centralized QA platform
- [Open Robotics Zulip](https://openrobotics.zulipchat.com/): Real-time chat, working group channels
- [ROS Index](https://index.ros.org/): Find the packages and the repositories
- [ROSCon](https://roscon.ros.org/): Annual developer conference, and the regional ROSCons

<!---
Rule of thumb for beginners:
"How do I ...?" goes to Robotics Stack Exchange.
"I think this is a bug" goes to a GitHub issue on the repository.
"What do you think about ...?" goes to Discourse or Zulip.
--->

---

# Let's join us !!!

- 1st, let's do it! We can always ask for the help!
- Be constructive, productive and inclusive! Let's say "we"!
- Respect, nobody works for fee. (Don't ignore feedback)
- But trust needs to be earned.
- Solve community problem, not only yours.
- Worldwide community / different culture.

<!---
From my ROSCon JP 2022 keynote: https://roscon.ros.org/jp/2022/presentations/1a.pdf
You do not need permission to contribute. Start small.
--->

---

## The Easiest 1st Contribution: Review a Pull Request

> It Is Open Source, You Can Just Do Things! (like pull request reviews)
> Katherine (Kat) Scott, [ROSCon 2026](https://vimeo.com/1233907982)

- ROS maintainers, like most open source maintainers, are stretched thin.
- Anyone with a moderate amount of software engineering experience can help by performing a pull request review.
- A kind, courteous and effective review takes about a cup of coffee ☕

see [Reviewing a pull request](https://docs.ros.org/en/rolling/The-ROS2-Project/Contributing/Reviewing-a-PR.html), [Triaging an issue](https://docs.ros.org/en/rolling/The-ROS2-Project/Contributing/Triaging-an-issue.html) and [Contributing to ROS](https://docs.ros.org/en/rolling/The-ROS2-Project/Contributing.html).

<!---
Reading other people's pull requests is also the fastest way to learn the code base.
Build the branch, run the tests, try it on your robot, and write what you saw. That is already a useful review.
--->

---

<style scoped>
section { font-size: 24px; }
table { font-size: 21px; }
</style>

# Official Documentation

[docs.ros.org](https://docs.ros.org/) is the single place to start, one site per distribution (e.g. [lyrical](https://docs.ros.org/en/lyrical/index.html), [rolling](https://docs.ros.org/en/rolling/index.html)).

| Section | What we find there |
| :--- | :--- |
| [Get Started](https://docs.ros.org/en/rolling/Get-Started.html) | Installation, environment setup, glossary |
| [First Steps](https://docs.ros.org/en/rolling/First-Steps.html) | **Learning path for the new users** |
| [ROS Framework](https://docs.ros.org/en/rolling/ROS-Framework.html) | Nodes, interfaces, parameters, client libraries, middleware |
| [Developer Tools](https://docs.ros.org/en/rolling/Developer-Tools.html) | Build, launch, introspection, debugging, visualization |
| [Capabilities](https://docs.ros.org/en/rolling/Capabilities.html) | Navigation, motion planning, perception, simulation |
| [Distributions](https://docs.ros.org/en/rolling/Releases.html) | Release notes, changelogs, schedule |
| [The ROS 2 Project](https://docs.ros.org/en/rolling/The-ROS2-Project.html) | Governance, contributing, roadmap, metrics |

<!---
The documentation was reorganized in 2026 around these sections, so many old links (Concepts/..., Tutorials/...) have moved.
Always pick the documentation of the distribution you actually installed, with the version selector at the bottom left.
--->

---

## How to Read the Documentation

Every page is tagged, so we can tell whether it is for us before reading it.

```text
Area: framework | Content type: tutorial | Level: beginner
```

- **Content type**
  - `about`: explains a concept, read it to understand
  - `tutorial` / `learning-path`: step by step, type along to learn
  - `how-to`: solves one specific task
  - `reference` / `release-note`: look up the details
- **Level**: `beginner`, `intermediate`, `expert`

<!---
Advice for the new users: read the "about" page of a concept first, then do the tutorial of the same concept.
Skip the pages marked expert for now.
--->

---

## [First Steps with ROS](https://docs.ros.org/en/rolling/First-Steps.html): Learning Path

1. Learn the fundamental concepts (About ROS, nodes, interfaces, parameters)
2. Install ROS and Turtlesim
3. Try nodes, topics, services, parameters and actions with Turtlesim
4. Learn about introspection with logs
5. Learn about launch files
6. Learn about data recording and playback
7. Learn about data visualization with RViz

After this, we are ready to write our own node with the client libraries.

<!---
This is the homework after this presentation. It takes about one or two days.
Turtlesim is a tiny 2D simulator, so no robot hardware is required.
--->

---

## Where Else to Look

- [ROS Index](https://index.ros.org/): package search, which distribution supports it
- [Per-package documentation](https://docs.ros.org/en/rolling/p/): API reference of each package
- [Robotics Enhancement Proposals (REPs)](https://reps.openrobotics.org/): designs and conventions
- [ROS 2 Design](https://design.ros2.org/): early design decisions (deprecated, but good to read)
- [ROSCon Talks](https://docs.ros.org/en/rolling/The-ROS2-Project/ROSCon-Content.html): videos from the community
- [Metrics](https://docs.ros.org/en/rolling/The-ROS2-Project/Metrics.html): how big the community is

<!---
REP means Robotics Enhancement Proposal, renamed from ROS Enhancement Proposal in 2025.
A REP is to ROS what a PEP is to Python.
--->

---

<style scoped>
section { font-size: 25px; }
table { font-size: 23px; }
</style>

# [Distributions](https://docs.ros.org/en/rolling/Releases.html)

A distribution is a versioned set of ROS packages, just like a Linux distribution.

| Distribution Name | Release Date | End Of Life Date | Note |
| :--- | :--- | :--- | :--- |
| Rolling Ridley | Continuous | N.A | Development |
| **Lyrical Luth** | May 22nd, 2026 | May 2031 | **Latest LTS** |
| Jazzy Jalisco | May 23rd, 2024 | May 2029 | LTS |
| Humble Hawksbill | May 23rd, 2022 | May 2027 | LTS |
| ~~Kilted Kaiju~~ | May 23rd, 2025 | November 2026 | EOL |

- New release every year around **World Turtle Day (May 23)**.
- LTS (5 years) in even years, standard release (1.5 years) in odd years.

<!---
Every distribution is named after a turtle, in alphabetical order.
EOL means no more bug fixes, security fixes or binary packages.
Next one is Makoa Mata-mata in May 2027, see the end of this deck.
--->

---

![bg 88%](./images/ros2_distro_timeline.png)

<!---
Three LTS distributions are supported at the same time right now: Humble, Jazzy and Lyrical.
Humble reaches End of Life in May 2027, so a new project should not start on Humble.
--->

---

## Which Distribution should I Use?

- **New to ROS 2**: the latest LTS, **Lyrical Luth** on Ubuntu 26.04.
- **Building a product**: an LTS distribution, and plan the upgrade before EOL.
- **Contributing to the ROS 2 core**: **Rolling Ridley**, all the development happens there first.
- Do not start on an EOL distribution, even if an old tutorial says so.
- Check that the packages we need are released, with [ROS Index](https://index.ros.org/).

<!---
The fixes are merged in rolling first, then backported to the active distributions when they do not break API or ABI.
A new distribution has fewer packages at the beginning, the third party packages follow in the next months.
--->

---

<style scoped>
section { font-size: 27px; }
</style>

# [Platform & Dependencies](https://docs.ros.org/en/rolling/Releases/lyrical/supported-platforms.html)

For Lyrical Luth:

- Tier 1: Ubuntu 26.04 Resolute (amd64 / arm64), Windows 11
- Tier 2: RHEL 10, and Tier 3: macOS, Debian Trixie, OpenEmbedded
- C++20 / C17 Standard, Python 3.12 - 3.14
- [colcon](https://colcon.readthedocs.io/en/released/) to build, `ament` as the build system (CMake / Python)
- `.msg`, `.srv` and `.action` files to define the interfaces ([OMG IDL 4.2](https://www.omg.org/spec/IDL/4.2) supported)
- Serializer is ROS 2 MiddleWare's responsibility
- Default middleware is `rmw_fastrtps_cpp`
- Steady, System and ROS clock available

<!---
Tier 1 means tested by CI and released as binary packages. Tier 3 means build from source, best effort.
On Ubuntu, installation is just "apt install ros-lyrical-desktop" after adding the ROS apt repository.
ROS clock is the simulation time support: the same code runs with the real clock and with the simulator clock.
--->

---

![bg 85%](./images/ros2_architecture_lyrical.png)

<!---
Architecture / Design.
Read it from the top. Our application uses a client library in its own language.
All the client libraries share the same C core (rcl), so the behavior is consistent between the languages.
rmw is the abstraction that hides the actual middleware. We can replace the middleware without changing the application.
--->

---

<style scoped>
section { font-size: 26px; }
table { font-size: 22px; }
</style>

# Architecture Layers

| Layer | Role | We touch it when... |
| :--- | :--- | :--- |
| [Client Libraries](https://docs.ros.org/en/rolling/ROS-Framework/About-Client-Libraries.html) `rclcpp` / `rclpy` | The API for our application: Node, Publisher, Timer, Executor | always, this is what we program against |
| `rcl` | Common logic in C shared by all the languages | we contribute to the core |
| [`rmw`](https://docs.ros.org/en/rolling/ROS-Framework/About-Middleware.html) | Interface to the middleware | we never call it directly |
| RMW implementation | Adapter to one middleware (Fast DDS, Zenoh...) | we choose one with `RMW_IMPLEMENTATION` |
| Middleware | Discovery, serialization, transport | we tune the network |

<!---
Beginners only need the top layer.
The lower layers matter when the network gets difficult: Wi-Fi, many robots, large data.
--->

---

![bg 75%](https://www.dre.vanderbilt.edu/DDS/images/dds-arch.png)

<!---
DDS is the middleware ROS 2 was originally designed on.
Topic based publish and subscribe, without a central broker, with QoS.
--->

---

# Data Distribution Service

The **OMG Data-Distribution Service for Real-Time Systems® (DDS®)** is the first open international middleware standard directly addressing publish-subscribe communications for real-time and embedded systems.

DDS introduces a virtual **Global Data Space** where applications can share information by simply reading and writing **data-objects** addressed by means of an application-defined name (Topic) and a key. DDS features fine and extensive control of **QoS** parameters, including reliability, bandwidth, delivery deadlines, and resource limits.

<!---
ROS 1 had a central master (roscore). ROS 2 has no master, the nodes discover each other.
That is the biggest architectural difference from ROS 1.
DDS is the default middleware but not the only one: Zenoh is also Tier 1, see the next slides.
--->

---

<style scoped>
section { font-size: 25px; }
table { font-size: 22px; }
</style>

# [RMW Implementations](https://docs.ros.org/en/rolling/Releases/lyrical/supported-platforms.html)

| RMW | Middleware | Tier | Note |
| :--- | :--- | :--- | :--- |
| `rmw_fastrtps_cpp` | eProsima Fast DDS | 1 | **Default** |
| `rmw_cyclonedds_cpp` | Eclipse Cyclone DDS | 1 | |
| `rmw_connextdds` | RTI Connext DDS | 1 | Commercial |
| `rmw_zenoh_cpp` | Eclipse Zenoh | 1 | `Non-DDS`, requires `Zenoh Router` (next slides) |

```shell
RMW_IMPLEMENTATION=rmw_zenoh_cpp ros2 run demo_nodes_cpp talker
```

<!---
All of them are Tier 1 in Lyrical. The application code does not change, only the environment variable.
The nodes that need to talk to each other should use the same RMW implementation.
--->

---

![bg right:20% fit](./images/zenoh.png)

# [RMW Zenoh](https://github.com/ros2/rmw_zenoh)

A ROS MiddleWare (RMW) that integrates [Zenoh](https://zenoh.io/) with ROS 2. [rmw_zenoh](https://github.com/ros2/rmw_zenoh) is the `Non-DDS` one of the **Tier 1** RMW implementations.

- **Tier 1** since Kilted Kaiju, maintained in the ROS 2 core ([ros2/rmw_zenoh](https://github.com/ros2/rmw_zenoh)).
- Binary packages are available.
- Designed for the networks where DDS has a hard time: Wi-Fi, WAN, robot to cloud.

**Note that [rmw_zenoh](https://github.com/ros2/rmw_zenoh) requires `Zenoh Router` daemon running.**

<!---
rmw_zenoh is not a 3rd party package: it is an official Tier 1 RMW implementation, tested and released with the distribution in the same way as the DDS based ones.
Design: https://github.com/ros2/rmw_zenoh/blob/rolling/docs/design.md
Without the Zenoh router, the nodes cannot discover each other, because multicast discovery is disabled by default.
--->

---

```shell
### Install
sudo apt install ros-lyrical-rmw-zenoh-cpp

### Start the zenoh router
ros2 run rmw_zenoh_cpp rmw_zenohd

### Talker and  Listener
RMW_IMPLEMENTATION=rmw_zenoh_cpp ros2 run demo_nodes_cpp talker
RMW_IMPLEMENTATION=rmw_zenoh_cpp ros2 run demo_nodes_cpp listener
```

- By default, discovery traffic is only in local host system. If network communication is needed, we need to [configure zenoh router and restart](https://github.com/ros2/rmw_zenoh?tab=readme-ov-file#connecting-multiple-hosts).
- uses CDR as the serialization format. (Compatible with DDS based RMWs)

<!---
Same serialization format does not mean the nodes with rmw_zenoh_cpp can talk to the nodes with a DDS based RMW directly. A bridge is required for that.
--->

---

# Basic Concepts

- [Node](https://docs.ros.org/en/rolling/ROS-Framework/About-Nodes.html) / [LifecycleNode](https://design.ros2.org/articles/node_lifecycle.html) / [Components](https://docs.ros.org/en/rolling/ROS-Framework/nodes/About-Composition.html)
- [Executor](https://docs.ros.org/en/rolling/ROS-Framework/client-libraries/About-Executors/About-Executors.html)
- [Topics](https://docs.ros.org/en/rolling/ROS-Framework/interfaces/About-Topics.html), [Services](https://docs.ros.org/en/rolling/ROS-Framework/interfaces/About-Services.html), [Parameters](https://docs.ros.org/en/rolling/ROS-Framework/About-Parameters.html) and [Actions](https://docs.ros.org/en/rolling/ROS-Framework/interfaces/About-Actions.html)
- [Logging](https://docs.ros.org/en/rolling/ROS-Framework/nodes/About-Logging/About-Logging.html)
- [Launch](https://docs.ros.org/en/rolling/Developer-Tools/About-Launch.html)
- [Bagging](https://docs.ros.org/en/rolling/ROS-Framework/interfaces/Working-with-interfaces/Recording-And-Playing-Back-Data/Recording-And-Playing-Back-Data.html)

<!---
These are the words we need to know to read any ROS 2 documentation.
The next slide shows all of them in one picture.
--->

---

![bg 88%](./images/ros2_graph_concept.png)

<!---
The ROS graph is the network of nodes and the connections between them.
A node is one program with one job. Nodes do not call each other directly, they only know the names of the topics, services and actions.
That is why we can replace the camera driver without touching the detector.
--->

---

<style scoped>
section { font-size: 26px; }
table { font-size: 22px; }
</style>

## Topic, Service or Action?

| | Topic | Service | Action |
| :--- | :--- | :--- | :--- |
| Pattern | Publish / Subscribe | Request / Response | Goal / Feedback / Result |
| Direction | One way, N to N | Two ways, N to 1 | Two ways, N to 1 |
| Duration | Continuous stream | Short | Long running, can be canceled |
| Example | Camera image, velocity command | Reset the map, get a status | Navigate to a pose, pick an object |
| Defined by | `.msg` | `.srv` | `.action` |

Quick guide: **data** is a topic, **question** is a service, **task** is an action.

<!---
The most common design question from beginners.
If the call takes more than a moment, or the user wants progress or cancel, it is an action.
--->

---

# [Node](https://docs.ros.org/en/rolling/ROS-Framework/About-Nodes.html)

- A node is a participant in the ROS graph, with one purpose
- A node can be a component
- Single process can be constructed with multi-components
- Component can be loaded during runtime via component container
- Intra-Process Manager

![bg right 100%](https://github.com/ros2/design/raw/gh-pages/img/intraprocess_communication/new_ipc.png)

<!---
One process can host one node or many nodes.
When the nodes are in the same process, the intra-process manager passes the message pointer without the middleware, so there is no copy and no serialization.
--->

---

# [Node LifeCycle](https://design.ros2.org/articles/node_lifecycle.html)

A managed life cycle for nodes allows greater control over the state of ROS system. It allows the launch system to ensure that all components have been instantiated correctly before it allows any component to begin executing its behavior. It will also allow nodes to be restarted or replaced on-line.

- Primary State
  - `Unconfigured`, `Inactive`, `Active` and `Finalized`
- Transition State
  - `Configuring`, `CleaningUp`, `ShuttingDown`, `Activating`, `Deactivating` and `ErrorProcessing`

<!---
A normal node starts working as soon as it is created. A lifecycle node waits to be configured and activated.
Typical use: start the sensor driver, wait until it is really ready, then activate the navigation.
--->

---

![bg 50%](./images/ros2_lifecycle_node.png)

<!---
Blue boxes are the primary states, yellow boxes are the transitions where our callbacks run.
--->

---

# [Components](https://docs.ros.org/en/rolling/ROS-Framework/nodes/About-Composition.html)

- Just like ROS 1 Nodelet
- Multiple nodes in a single process
- Can load and unload the composable node
- Composable nodes as shared libraries

<!---
Recommendation: always write the node as a component.
Then we can decide later whether it runs in its own process (isolation) or together with the others (performance), without changing the code.
--->

---

<style scoped>
section { font-size: 26px; }
</style>

# [Executor](https://docs.ros.org/en/rolling/ROS-Framework/client-libraries/About-Executors/About-Executors.html)

ROS 2 provides executor class aside from Node class, which dispatches the callbacks of subscriptions, timers, services and any waitables. This is what `spin()` does.

- `SingleThreadedExecutor`: single thread to dispatch task and execute.
- `MultiThreadedExecutor`: multi-thread to dispatch task and execute.
- `EventsExecutor`: uses events queue to execute the entities.
- **`EventsCBGExecutor`**: events queue with callback groups and multi-thread. (Lyrical or later)
- ~~`StaticSingleThreadedExecutor`~~ (deprecated)

<!---
A node only defines the callbacks. The executor decides when and on which thread each callback runs.
Callback groups tell the executor which callbacks may run in parallel: MutuallyExclusive or Reentrant.
EventsCBGExecutor is explained in the Lyrical section.
--->

---

# [Topics](https://docs.ros.org/en/rolling/ROS-Framework/interfaces/About-Topics.html)

![ros2 topic](./images/Topic-MultiplePublisherandMultipleSubscriber.gif)

<!---
Many publishers and many subscriptions can share one topic. They do not know each other, only the topic name and the type.
--->

---

# [Service](https://docs.ros.org/en/rolling/ROS-Framework/interfaces/About-Services.html)

![ros2 service](./images/Service-MultipleServiceClient.gif)

<!---
Many clients, one server. The response goes back only to the client that sent the request.
--->

---

![bg 60%](./images/ros2_service_stack.png)

<!---
A service is built on two topics underneath, request and reply.
--->

---

# [Parameter](https://docs.ros.org/en/rolling/ROS-Framework/About-Parameters.html)

- No parameter server
- Parameters are hosted in Node
- Async / Sync Parameter Client
- `get`, `set`, `list`, `delete` and `describe` methods
- user callback to validate parameter change

<!---
A parameter is a named configuration value of a node: integer, float, string, bool or arrays of them.
We can set them from a YAML file at startup, or change them at runtime with "ros2 param set".
--->

---

# Parameter Events

![ros2 parameter events](./images/ros2_parameter_events.png)

<!---
Every parameter change is published on the /parameter_events topic, so the other nodes can react to it.
--->

---

# [Actions](https://docs.ros.org/en/rolling/ROS-Framework/interfaces/About-Actions.html)

![ros2 action](./images/Action-SingleActionClient.gif)

<!---
An action is a long running task: the client sends a goal, receives feedback while it runs, and gets the result at the end.
The client can cancel the goal at any time.
--->

---

![ros2 action design](./images/ros2_action.png)

<!---
An action is built from three services (send goal, cancel goal, get result) and two topics (feedback, status).
Remember this, it comes back in the rosbag2 action support.
--->

---

![bg 85%](./images/ros2_logging_architecture_lyrical.png)

<!---
Logging.
A log message goes to three outputs: the console, the /rosout topic, and an external logging backend.
The red box is new in Lyrical Luth, it is explained in the Lyrical section.
--->

---

# [Logging](https://docs.ros.org/en/rolling/ROS-Framework/nodes/About-Logging/About-Logging.html)

- logging subsystem can output the log to console, `/rosout` topic and the external backend (files by default).
- `/rosout` topic is to publish and subscribe all logging data in ROS 2 system.
- Multiple severity levels are supported. (`DEBUG`, `INFO`, `WARN`, `ERROR` and `FATAL`)
- Environmental variables to support log configuration and format.
- Logging backend can be selected at runtime. (Lyrical or later)

<!---
Never use printf or print in a node. Use the logger, then the message gets the node name, the severity, the timestamp, and reaches all the three outputs.
--->

---

# [Launch](https://docs.ros.org/en/rolling/Developer-Tools/About-Launch.html)

- Similar with ROS 1 `roslaunch`.
- The launch system in ROS 2 is meant to automate the running of many nodes with a single command.
- ROS 2 launch files can be written in Python, XML, or YAML.
- Parameters, remapping rules arguments and process related events are supported.

see more details for https://design.ros2.org/articles/roslaunch.html.

<!---
A real robot runs tens of nodes. Nobody opens tens of terminals, we write one launch file.
For beginners, XML or YAML launch files are easier to read than Python.
--->

---

# [rosbag2](https://docs.ros.org/en/rolling/ROS-Framework/interfaces/Working-with-interfaces/Recording-And-Playing-Back-Data/Recording-And-Playing-Back-Data.html)

- `ros2 bag` is a command line tool for recording and playing back the data in your ROS 2 system.
- backend storage can be configured either [MCAP](https://mcap.dev/) (default from Iron) or [SQLite3](https://www.sqlite.org/) (default until humble)
- Not only for **topics**, but **services** (Jazzy or later) and **actions** (Kilted or later) can be also recorded and played back.

<!---
A bag is the flight recorder of the robot.
Record on the robot, play back at the desk, and the nodes cannot tell the difference from the real sensors.
--->

---

## `ros2` Command Line Cheat Sheet

```shell
ros2 run <package> <executable>       # start a node
ros2 launch <package> <launch file>   # start many nodes
ros2 node list / info                 # who is running?
ros2 topic list / echo / pub / hz     # look into the topics
ros2 service list / call / echo       # look into the services
ros2 action list / send_goal / echo   # look into the actions
ros2 param list / get / set           # configuration of the nodes
ros2 bag record / play / info         # record and play back
ros2 log watch / set                  # logs and log levels (Lyrical or later)
ros2 doctor --report                  # check the setup
```

<!---
Almost everything is "ros2 <noun> <verb>". Add --help to any of them.
This is the introspection: we can look into a running system without changing the code.
--->

---

# [Demos](https://github.com/ros2/demos) / [Examples](https://github.com/ros2/examples)

- [Topic](https://github.com/ros2/demos/tree/rolling/demo_nodes_cpp)
- [Service](https://github.com/ros2/demos/tree/rolling/demo_nodes_cpp)
- [Parameter](https://github.com/ros2/demos/tree/rolling/demo_nodes_cpp)
- [Action](https://github.com/ros2/demos/tree/rolling/action_tutorials/action_tutorials_cpp)
- [Lifecycle](https://github.com/ros2/demos/tree/rolling/lifecycle)
- [Composition](https://github.com/ros2/demos/tree/rolling/composition)

<!---
### Topic
ros2 run demo_nodes_cpp talker
ros2 run demo_nodes_cpp listener
ros2 topic list
ros2 topic info /chatter
ros2 node list

### Service
ros2 run demo_nodes_cpp add_two_ints_server
ros2 service list
ros2 run demo_nodes_cpp add_two_ints_client

### Parameter
ros2 run demo_nodes_cpp parameter_blackboard
ros2 param set /parameter_blackboard greeting hello
ros2 param list
ros2 param get /parameter_blackboard greeting

### Action
ros2 run action_tutorials_cpp fibonacci_action_server
ros2 action list
ros2 action info /fibonacci
ros2 run action_tutorials_cpp fibonacci_action_client

# Lifecycle
ros2 run lifecycle lifecycle_talker
ros2 run lifecycle lifecycle_listener
ros2 run lifecycle lifecycle_service_client
ros2 lifecycle nodes
ros2 lifecycle get /lc_talker

# Composition
ros2 component types
ros2 run rclcpp_components component_container
ros2 component list
ros2 component load /ComponentManager composition composition::Talker
ros2 component load /ComponentManager composition composition::Listener
ros2 component list
--->

---

<style scoped>
section { font-size: 27px; }
</style>

# Remarkable Features

- [Quality of Service](https://docs.ros.org/en/rolling/ROS-Framework/interfaces/topics/About-Quality-of-Service-Settings.html)
- [Physical Domain](https://docs.ros.org/en/rolling/ROS-Framework/nodes/About-Domain-ID.html) / [Discovery Range Control](https://docs.ros.org/en/rolling/Developer-Tools/Launch/Improved-Dynamic-Discovery.html)
- [ROS 2 Security](https://docs.ros.org/en/rolling/Developer-Tools/Launch/Security/About-Security.html)
- [True Zero Copy / Loaned Message](https://docs.ros.org/en/rolling/ROS-Framework/client-libraries/Working-with-Client-Libraries/Configure-ZeroCopy-loaned-messages.html)
- Sync / Async Publisher Mode
- Wait for Acknowledgement
- [Content Filtered Topics](https://docs.ros.org/en/rolling/ROS-Framework/interfaces/topics/Working-with-topics/Content-Filtering-Subscription.html)
- [Network Identifier (ToS, DSCP)](https://design.ros2.org/articles/unique_network_flows.html)
- [Micro-Controller Support (Micro-ROS)](https://micro.ros.org/)
- [Service](https://docs.ros.org/en/rolling/ROS-Framework/interfaces/Working-with-interfaces/Recording-And-Playing-Back-Data/Recording-And-Playing-Back-Data.html#record-inspect-and-play-back-services) / [Action](https://docs.ros.org/en/rolling/ROS-Framework/interfaces/actions/Working-with-actions/Action-Introspection.html) Introspection and rosbag2 support

<!---
These are the features that make ROS 2 usable in a product, not only in a lab.
Beginners do not need all of them on the first day, but it is good to know they exist.
--->

---

# [Quality of Service](https://docs.ros.org/en/rolling/ROS-Framework/interfaces/topics/About-Quality-of-Service-Settings.html)

- QoS policies such as history, depth, reliability, durability, deadline so on.
- QoS preset profiles, e.g) system_default, sensor_data and service.
- QoS events, callback to be fired based on the event, i.e) deadline missed, liveliness missed.
- QoS incompatibility can happen between publisher and subscriber.
- MatchedEvent can be generated when any publisher and subscription establishes or drops the connection between them.

<!---
The number one beginner trap: "the topic is there, but my subscription receives nothing".
Usually the publisher is best effort and the subscription asks for reliable, so they are incompatible and never connect.
Check with "ros2 topic info --verbose".
--->

---

# `ROS_DOMAIN_ID` Partition

- [ROS_DOMAIN_ID](https://docs.ros.org/en/rolling/ROS-Framework/nodes/About-Domain-ID.html), primary mechanism for having different logical networks share a physical network is known as the Domain ID.

# [Improved Dynamic Discovery](https://docs.ros.org/en/rolling/Developer-Tools/Launch/Improved-Dynamic-Discovery.html)

- Discovery protocol initiated in the same subnet By default.
- User can configure the discovery range with environmental variable, such as only localhost, specific peers.

<!---
In a classroom or an office, everybody is on the same network, and all the robots see each other by default.
Give each person or each robot a different ROS_DOMAIN_ID, or limit the discovery to localhost.
--->

---

# [ROS 2 Security](https://docs.ros.org/en/rolling/Developer-Tools/Launch/Security/About-Security.html)

The ability to secure communications among nodes within the ROS 2 computational graph.
Security files enable encryption and authentication, and define policies both for individual nodes and for the overall ROS graph.

see [Setting up security](https://docs.ros.org/en/rolling/Developer-Tools/Launch/Security/Introducing-ros2-security.html) for more details.

<!---
Security is off by default. Without it, anyone on the same network can publish a velocity command to the robot.
--->

---

<style scoped>
section { font-size: 26px; }
</style>

# [Zero Copy Loaned Message](https://docs.ros.org/en/rolling/ROS-Framework/client-libraries/Working-with-Client-Libraries/Configure-ZeroCopy-loaned-messages.html)

![bg right:30% fit](./images/Fast-DDS_shared_memory_final.png)

- True Zero Copy / Write Just Once
- No encapsulation / No Serialization
- Copy-Less communication channel using shared memory.
- Application borrows memory from RMW Implementation.
- `LoanedMessage` class is used by application to borrow the memory during publication.
- bound data type only supported. (plain data type)

see [LoanedMessage Talker Demo](https://github.com/ros2/demos/blob/rolling/demo_nodes_cpp/src/topics/talker_loaned_message.cpp).

<!---
For large data between processes on the same machine, such as images and point clouds.
The publisher writes the data once into shared memory, and the subscriptions read the same memory.
# Final True Zero Copy Data Sharing
# https://fast-dds.docs.eprosima.com/en/latest/fastdds/use_cases/zero_copy/zero_copy.html
--->

---

# Sync / Async Publication

in general with ROS 2, we recommend async send not to block the application threads, so that application can be available for tasks in application perspective. on the other hand, async causes context switches, this could affect the latency.

- eProsima Fast-DDS can be configured (default async)
  - see [Publication Mode](https://github.com/ros2/rmw_fastrtps/blob/rolling/README.md#change-publication-mode) to change this behavior.
- Eclipse Cyclonedds only supports sync send.

<!---
publish() returns before the data is actually on the wire in async mode.
--->

---

# Wait for Acknowledgements

Publisher can block until all the data written is acknowledged by all the matched reliable subscriptions, or the timeout elapses, whichever happens first.

- Available Humble or later
- Publisher can check if the message is delivered to reliable subscriptions
- Use case for emergency / critical message

<!---
publisher->wait_for_all_acked(timeout)
Returns true when all the samples have been acknowledged by all the reliable matched subscriptions, false on timeout.
--->

---

<style scoped>
section { font-size: 26px; }
</style>

# [Content Filtered Topics](https://docs.ros.org/en/rolling/ROS-Framework/interfaces/topics/Working-with-topics/Content-Filtering-Subscription.html)

- Subscription receives only the messages that match the filter expression.
- Optimization to conserve network resource.
- [ROS2 Design Overview](https://github.com/ros2/design/pull/282)

  | RMW | Content Filter Supported? |
  | :--- | :--- |
  | `rmw_fastrtps_cpp` | Supported |
  | `rmw_connextdds` | Supported |
  | `rmw_cyclonedds_cpp` | Not Supported |
  | `rmw_zenoh_cpp` | Not Supported |

<!---
When it is not supported by the RMW implementation, the subscription is still created, without the filter.
--->

---

![bg 80%](https://github.com/ros2/design/raw/bd35300c2485e50566d5363c5f4465672a605fc7/img/content_filter/contents_filter_overview.png)

<!---
The filter is evaluated on the publisher side when possible, so the unwanted messages never go on the network.
--->

---

ContentFilteredTopic provides the improvement for CPU consumption and network traffic.

- Reader can get what they need to receive.
- Much less network consumption and user callbacks.
- Application can be agnostic from filtering.
- Filtering expression and parameter is really flexible.
- Filtering can be reconfigured at runtime.

<!---
# details can be found on https://discourse.ros.org/t/rmw-proposal-content-filtered-topic-suport/16113/6
ros2 log watch (new in Lyrical) uses content filtered topics on /rosout.
--->

---

# [Network Identifier (ToS, DSCP)](https://design.ros2.org/articles/unique_network_flows.html)

- Differentiated Services is a widely-used QoS architecture for IP networks. The required DS-based QoS is set by the application in the 6-bit DS Code Point (DSCP) sub-field of the 8-bit DS field in the IP packet header.

- 5G network 5QI: The Network Exposure Function (NEF) in the 5G core network provides robust and secure API for QoS specification. This API enables applications to programmatically (HTTP-JSON) specify required QoS by associating 5G QoS Identifiers (5QIs) to flow identifers, as shown in the figure next.

<!---
# Ericsson AB : https://github.com/ros2/design/pull/304
--->

---

![bg 80%](./images/ros2-app-5gs-network-programmability.png)

<!---
# Network Identifier can be gotten from RMW interface,
# then user can control network via iptables or so on.
--->

---

![bg right:30% fit](./images/micro-ROS_big_logo.png)

# [Micro-Controller Support](https://micro.ros.org/)

***puts ROS 2 onto microcontrollers!***

- Extend ROS 2 for Micro-Controllers / Real-Time OS
- ROS 2 agent proxy required
- [eXtremely Resource Constrained Environment DDS](https://www.omg.org/spec/DDS-XRCE/)

<!---
A microcontroller is too small for the full ROS 2 stack.
micro-ROS gives it the same concepts (node, topic, service), and an agent on the main computer bridges it into the ROS graph.
--->

---

![bg 70%](https://micro-ros.github.io/img/micro-ROS_architecture.png)

<!---
Same layering as ROS 2: client library on top, rmw in the middle, and Micro XRCE-DDS at the bottom.
--->

---

# [rosbag2 service support](https://docs.ros.org/en/rolling/ROS-Framework/interfaces/Working-with-interfaces/Recording-And-Playing-Back-Data/Recording-And-Playing-Back-Data.html#record-inspect-and-play-back-services)

This feature depends on [Service introspection](https://github.com/ros2/ros2/issues/1285) implemented in Iron. rosbag2 takes advantage of it to record all service requests and responses, and also replays service data from the bag file.

This feature allows you to debug/enhance/test/simulate the ROS 2 services more efficiently.

<!---
Original Issue: https://github.com/ros2/rosbag2/issues/773
Service introspection publishes every request and response on a hidden topic <service>/_service_event.
--->

---

![bg 90%](./images/rosbag2_service_support.png)

<!--

NOTE: add one more dash "->", this is to avoid html comment directive.

```mermaid
graph LR
  A[Service Client A] <-> D((Request/Response))
  B[Service Client B] <-> D((Request/Response))
  C[Service Client C] <-> D((Request/Response))
  D((Request/Response)) <-> E[Service Server]
```

```mermaid
graph LR
  A[Service Client A] <-> D((Request/Response))
  B[Service Client B] <-> D((Request/Response))
  C[Service Client C] <-> D((Request/Response))
  D((Request/Response)) <-> E[Service Server]
  D((Request/Response)) -- /service_events -> F{Service Introspection}
  F{Service Introspection} -- recording -> G[rosbag2 service]
  G[rosbag2 service] -- replaying -> D((Request/Response))
```

-->

---

- Recording

  ```shell
  # All services and all topics
  ros2 bag record --all
  # All topics
  ros2 bag record --all-topics
  # All services
  ros2 bag record --all-services
  ```

- Playback

  ```shell
  ros2 bag play --publish-service-requests bag_path
  ```

Please check out [Managing Service Data Tutorial](https://docs.ros.org/en/rolling/ROS-Framework/interfaces/Working-with-interfaces/Recording-And-Playing-Back-Data/Recording-And-Playing-Back-Data.html#record-inspect-and-play-back-services) and [Design Document](https://github.com/ros2/rosbag2/blob/rolling/docs/design/rosbag2_record_replay_service.md) for more information.

<!---
Introspection must be enabled on the service server and client, it is off by default.
--->

---

<style scoped>
section { font-size: 26px; }
</style>

# [rosbag2 action support](https://docs.ros.org/en/rolling/ROS-Framework/interfaces/Working-with-interfaces/Recording-And-Playing-Back-Data/Recording-And-Playing-Back-Data.html#record-play-data-action)

[Action introspection](https://docs.ros.org/en/rolling/ROS-Framework/interfaces/actions/Working-with-actions/Action-Introspection.html) is available in Kilted or later. Since an action consists of 3 services and 2 topics, the same mechanism of the service introspection is extended to the actions.

- `ros2 action echo <action name>` to see goals, feedback and results on the command line.
- rosbag2 records the action goals, feedback and results.
- rosbag2 sends the recorded goals again to the action server during playback.

This allows us to debug / test / simulate the long running tasks, such as navigation or manipulation.

<!---
Design: https://github.com/ros2/rosbag2/pull/1928 and implementation https://github.com/ros2/rosbag2/pull/1955
With this, topics, services and actions are all covered by rosbag2. That was one of the missing pieces listed in my ROSCon JP 2022 keynote.
--->

---

![bg 85%](./images/rosbag2_action_support.png)

<!---
Same picture as the service support, one level up.
Action introspection exposes the three services through their _service_event topics, plus the feedback and status topics.
rosbag2 records those, and plays them back as an action client.
--->

---

<style scoped>
section { font-size: 25px; }
</style>

- Enable the introspection (off by default)

  ```shell
  ros2 run action_tutorials_py fibonacci_action_server --ros-args \
    -p action_server_configure_introspection:=contents
  ```

- Recording

  ```shell
  # All actions, or the specific actions
  ros2 bag record --all-actions
  ros2 bag record --actions /fibonacci
  ```

- Playback

  ```shell
  ros2 bag play --send-actions-as-client bag_path
  ```

Please check out [Managing Action Data Tutorial](https://docs.ros.org/en/rolling/ROS-Framework/interfaces/Working-with-interfaces/Recording-And-Playing-Back-Data/Recording-And-Playing-Back-Data.html#record-play-data-action) for more information.

<!---
The client needs action_client_configure_introspection:=contents as well.
ros2 bag info shows the number of actions recorded in the bag.
--->

---

# What's New in [Lyrical Luth](https://docs.ros.org/en/rolling/Releases/Release-Lyrical-Luth.html)

The twelfth release of ROS 2, **LTS supported until May 2031**.

- **Embrace Embodied AI**: `rosidl::Buffer`
- **Expand Accessibility**: `AsyncNode` for rclpy, `ros2 log` CLI
- **Support Production**: `EventsCBGExecutor`, `rcl_logging_implementation`
- And more: rosbag2, CLI, launch, URDF, tracing...

<!---
The three bold words are the ROS 2 vision for Lyrical from "The State of ROS" at ROSCon 2026.
The next slides pick up the five features worth knowing for the new users.
--->

---

<style scoped>
section { font-size: 26px; }
</style>

## [EventsCBGExecutor](https://docs.ros.org/en/rolling/ROS-Framework/client-libraries/About-Executors/About-Executors.html) (rclcpp)

Callback Group Events Executor uses an events queue to process the ready entities, with the support for multiple threads and multiple sources of ROS time.

- **10% to 15% less CPU** compared to the Single and Multi threaded executors.

```cpp
rclcpp::executors::EventsCBGExecutor executor;
executor.add_node(node);
executor.spin();
```

```shell
ros2 run rclcpp_components component_container --executor-type events-cbg
```

<!---
The classic executors ask "is anything ready?" by rebuilding a wait set again and again, which costs CPU even when the robot is idle.
The events executors get an event pushed into a queue when something is ready.
ROSCon 2026 talk: "The new executor on the block - Is it any good?" https://vimeo.com/1233910757
See ros2/rclcpp#3097, #3134 and #3137.
--->

---

<style scoped>
section { font-size: 23px; }
</style>

## [AsyncNode](https://docs.ros.org/en/rolling/ROS-Framework/nodes/Working-with-nodes/Writing-An-Async-Node-With-Asyncio-Python.html) (rclpy)

`AsyncNode` runs on the `asyncio` event loop, so we can `await` in any subscription, service and timer callback.

```python
from rclpy.experimental import AsyncNode

class HelloWorldNode(AsyncNode):
    def __init__(self):
        super().__init__('hello_world_node')
        self._timer = self.create_timer(5.0, self._cb)

    async def _cb(self):
        self.get_logger().info('Hello')
        await self.get_clock().sleep(1.0)   # sim-time aware
        self.get_logger().info('World!')
```

Significantly less CPU than the default `SingleThreadedExecutor`.

<!---
Before: calling a service from inside a callback and waiting for the response was a classic deadlock for beginners.
Now it is "response = await client.call(request)".
It is under rclpy.experimental in Lyrical, so the API may still change.
ROSCon 2026 talk: "AsyncNode: Native asyncio Comes to rclpy" https://vimeo.com/1233895039
See ros2/rclpy#1620.
--->

---

![bg 85%](./images/rosidl_buffer.png)

<!---
rosidl::Buffer, also known as accelerated memory transport.
Physical AI means cameras and models on the GPU. Copying every image from GPU to CPU to publish it, and back to GPU to use it, wastes most of the time.
--->

---

<style scoped>
section { font-size: 26px; }
</style>

## [rosidl::Buffer](https://docs.ros.org/en/rolling/ROS-Framework/interfaces/Working-with-interfaces/Buffer-Backends/About-Buffer-Backends.html) (Accelerated Memory Transport)

- All `uint8[]` fields are now `rosidl::Buffer<uint8_t>` in C++, instead of `std::vector<uint8_t>`.
- It still behaves like `std::vector<uint8_t>` by default, the existing code keeps working.
- `rosidl::BufferBackend` plugin lets the bytes live in **vendor-specific memory such as GPU**.
- No change in the `.msg` files or the pub/sub API.
- Falls back to the standard CPU serialization when publisher and subscription do not share a compatible backend.
- Available with `rmw_fastrtps_cpp` and `rmw_zenoh_cpp`.

see [Using rosidl::Buffer backends](https://docs.ros.org/en/rolling/ROS-Framework/interfaces/Working-with-interfaces/Buffer-Backends/Using-Buffer-Backends.html) and [Writing a rosidl::Buffer backend](https://docs.ros.org/en/rolling/ROS-Framework/interfaces/Working-with-interfaces/Buffer-Backends/Writing-a-Buffer-Backend.html).

<!---
Three ways to avoid copies in ROS 2, each for a different case:
intra-process communication for the nodes in the same process,
loaned messages for the processes on the same machine through shared memory,
rosidl::Buffer when the data does not live in CPU memory at all.
ROSCon 2026 talk: "Accelerated Memory Transports: Hardware accelerated pipelines for physical AI in ROS 2 Lyrical" https://vimeo.com/1233894356
--->

---

<style scoped>
section { font-size: 26px; }
</style>

## [rcl_logging_implementation](https://docs.ros.org/en/rolling/ROS-Framework/nodes/About-Logging/About-Logging.html#rcl-logging-implementation)

enables **runtime dynamic loading of logging backends**, similar to how `rmw_implementation` works for middleware selection.

- Before: the backend was linked into `rcl` at build time, changing it required rebuilding `rcl`.
- Lyrical: just set the environment variable. No rebuild of `rcl` or the application.

```shell
export RCL_LOGGING_IMPLEMENTATION=rcl_logging_spdlog   # default, log files
export RCL_LOGGING_IMPLEMENTATION=rcl_logging_noop     # no external logging
export RCL_LOGGING_IMPLEMENTATION=rcl_logging_syslog   # 3rd party
export RCL_LOGGING_IMPLEMENTATION=rcl_logging_journal  # 3rd party
```

<!---
The picture is in the Logging slide of the Basic Concepts.
If the requested backend cannot be found, it falls back to the default implementation.
Static linking is still possible for embedded systems.
See ros2/rcl#1178, ros2/rcl#1276 and ros2/rcl_logging#135.
ROSCon 2026 talk: "ros2log new CLI and rcl_logging_implementation for Lyrical Luth" https://vimeo.com/1233910295
--->

---

<style scoped>
section { font-size: 26px; }
</style>

## `ros2 log` Command Line Interface

New CLI to unify the ROS 2 log control, proposed as [REP-0156](https://reps.openrobotics.org/rep-0156-2026/).

```shell
# show the logs from /rosout, filtered
ros2 log watch --level WARN
ros2 log watch --regex controller
ros2 log watch --logger controller_server --level DEBUG

# runtime log level control
ros2 log levels
ros2 log list
ros2 log get /controller_server
ros2 log set /controller_server DEBUG
```

<!---
Before: all the logs of all the nodes mixed in one terminal, and a long "ros2 service call .../set_logger_levels ..." to change a level.
list / get / set work for the nodes created with enable_logger_service=true.
watch uses content filtered topics on /rosout when the RMW implementation supports it.
REP-0156 is in Draft status.
--->

---

# 3rd Party Packages

- [Fast-DDS Discovery Server](https://docs.ros.org/en/rolling/Developer-Tools/Launch/Discovery-Server/Discovery-Server.html)
- [Global Persistent Parameter Server](https://github.com/fujitatomoya/ros2_persist_parameter_server)
- [rcl_logging_syslog](https://github.com/fujitatomoya/rcl_logging_syslog) with FluentBit / Fluentd
- [rcl_logging_journal](https://github.com/fujitatomoya/rcl_logging_journal) with systemd-journald
- [ros2ai](https://github.com/fujitatomoya/ros2ai), next-gen CLI with LLMs.
- [Service Load-Balancing (PoC)](https://github.com/barry-Xu-2018/ros2_load_balancing_service/)

<!---
Packages around the core that help to build and operate a real system.
--->

---

![bg right:40% fit](./images/discovery_server.png)

# [Fast-DDS Discovery Server](https://docs.ros.org/en/rolling/Developer-Tools/Launch/Discovery-Server/Discovery-Server.html)

The Discovery Server provides a Client-Server Architecture that allows nodes to connect with each other using an intermediate server. Each node functions as a discovery client, sharing its info with one or more discovery servers and receiving discovery information from it. This reduces discovery-related network traffic and it does not require multicasting capabilities.

<!---
The default discovery uses multicast: everybody announces to everybody. That does not scale on Wi-Fi or with hundreds of nodes, and multicast is often blocked in the cloud.
--->

---

# [Global Persistent Parameter Server](https://github.com/fujitatomoya/ros2_persist_parameter_server)

ROS 2 Persistent Parameter Server, that resides in the ROS 2 system to serve the parameter daemon. The other nodes(e.g the client demo provided in the code) can write/read the parameter in Parameter Server, and **Parameter Server is able to store the parameter into the persistent storage which user can specify such as tmpfs, nfs, or disk**.

see more details for https://github.com/fujitatomoya/ros2_persist_parameter_server

<!---
ROS 2 parameters live in each node and are lost when the node exits.
This is for the system wide values that must survive a reboot, such as calibration.
--->

---

![bg 85%](https://github.com/fujitatomoya/ros2_persist_parameter_server/raw/rolling/images/overview_architecture.png)

<!---
Comment Here
--->

---

# [rcl_logging_syslog](https://github.com/fujitatomoya/rcl_logging_syslog) with FluentBit / Fluentd

[rcl_logging_syslog](https://github.com/fujitatomoya/rcl_logging_syslog) uses [SYSLOG(3)](https://man7.org/linux/man-pages/man3/syslog.3.html) to send the log data to [rsyslog](https://www.rsyslog.com/) a.k.a **rocket-fast system for log processing** 🚀.

The main objective is that **Enabling ROS 2 logging system with Cloud-Native Log Management and Observability**.

```shell
apt install ros-lyrical-rcl-logging-syslog
export RCL_LOGGING_IMPLEMENTATION=rcl_logging_syslog
```

We do not have to rebuild anymore, thanks to `rcl_logging_implementation` !!!

<!---
Use this when the logs of a fleet of robots should go to a log pipeline: rsyslog, FluentBit or Fluentd, then Loki, Elasticsearch or the cloud.
On Kilted or older, rcl must be rebuilt with this backend.
--->

---

![bg 75%](https://github.com/fujitatomoya/rcl_logging_syslog/raw/rolling/doc/images/architecture_overview.png)

<!---
Comment Here
--->

---

<style scoped>
section { font-size: 26px; }
</style>

# [rcl_logging_journal](https://github.com/fujitatomoya/rcl_logging_journal) with systemd-journald

[rcl_logging_journal](https://github.com/fujitatomoya/rcl_logging_journal) uses the [journald native protocol](https://systemd.io/JOURNAL_NATIVE_PROTOCOL/) to write **structured, indexed log records** straight into [systemd-journald](https://www.freedesktop.org/software/systemd/man/latest/systemd-journald.service.html), the system journal that is already running on every systemd based Linux host.

- `journalctl` becomes the ROS 2 log tool, with per-node filtering.
- Built-in rotation and retention, no log directory to manage.
- Trusted metadata (`_PID`, `_UID`, `_EXE`, `_BOOT_ID`...) added by journald.
- Containers log into the **host** journal by binding one socket.
- **Zero additional daemons or configuration.**

<!---
ROS 2 writes log files by default, but ships no tool to read them. It is grep and less over ~/.ros/log.
Linux already has that tool, journalctl.
Difference from rcl_logging_syslog: syslog is for shipping the logs to a pipeline, journal is for looking at the logs on the robot right away. Both can be forwarded to FluentBit.
Linux with systemd is required. Supported on humble, jazzy, kilted, lyrical and rolling.
--->

---

![bg 85%](https://github.com/fujitatomoya/rcl_logging_journal/raw/rolling/doc/images/architecture_overview.svg)

<!---
A log record is not a text line, it is a set of KEY=VALUE fields.
So "journalctl ROS2_NODE_NAME=talker" is an index lookup, not a text scan.
--->

---

<style scoped>
section { font-size: 26px; }
</style>

```shell
export RCL_LOGGING_IMPLEMENTATION=rcl_logging_journal
ros2 run demo_nodes_cpp talker &
ros2 run demo_nodes_py listener &

### follow the logs of one node
journalctl -f ROS2_NODE_NAME=talker
### warnings or above, for this distribution
journalctl -p warning ROS2_DISTRO=lyrical
### what happened in the previous boot?
journalctl -b -1 ROS2_NODE_NAME=talker
### all the fields of the last record
journalctl ROS2_NODE_NAME=talker -o verbose -n 1
```

see more details for https://github.com/fujitatomoya/rcl_logging_journal

<!---
On Lyrical or later, just build rcl_logging_journal in the workspace and set the environment variable.
Reading the system journal as a regular user requires the systemd-journal group.
--->

---

<style scoped>
p { text-align: center; }
</style>

See how it works 🔥

![h:470](https://github.com/fujitatomoya/rcl_logging_journal/raw/rolling/doc/images/demo.gif)

<!---
talker and listener with rcl_logging_journal, filtered live with journalctl.
--->

---

# [ros2ai](https://github.com/fujitatomoya/ros2ai)

[ros2ai](https://github.com/fujitatomoya/ros2ai) is a <span style="color:red">next-generation</span> [ROS 2](https://github.com/ros2) command line interface extension with [OpenAI](https://openai.com/), [Anthropic](https://www.anthropic.com/) and [Ollama](https://github.com/ollama/ollama).

```shell
apt install ros-lyrical-ros2ai
ros2 ai "what topics are available?"
```

![bg right:45% fit](https://github.com/fujitatomoya/ros2ai/raw/rolling/doc/images/ros2ai_overview.png)

<!---
Especially for the ROS 2 beginners and students who do not really know ros2cli yet.
No sub-command at all, just ros2 ai "whatever your request".
Any OpenAI compatible endpoint works, including the local models with Ollama.
--->

---

<style scoped>
section { font-size: 25px; }
</style>

## How `ros2 ai` Works

- **Single entry point**: `ros2 ai "<request>"`, a question about ROS 2 or an operation against the ROS 2 system.
- **Tool Calling**: AI decides by itself to inspect and operate the system with [ros2cli](https://github.com/ros2/ros2cli).
  - read-only commands (`node list`, `topic echo`...) run automatically.
  - the commands that change the system (`topic pub`, `param set`...) require the user confirmation.
- **Documentation Grounding**: answers are grounded in the official [ROS 2 documentation](https://docs.ros.org/en/rolling/) of the running distribution, and cite the page.
- **Session**: `ros2 ai --continue "<request>"` keeps the context.
- **Multiple Language Support**: ask in your own language.

<!---
I need "what", not "where". Browsing, clicking and typing many times to get to the information is a barrier for beginners.
--dry-run only prints the commands, --trace prints every tool call with its output.
--->

---

<style scoped>
p { text-align: center; }
</style>

See how it works 🔥

![h:470](https://github.com/fujitatomoya/ros2ai/raw/rolling/doc/images/ros2ai_demo.gif)

<!---
Full quality video: https://github.com/fujitatomoya/ros2ai/raw/rolling/doc/images/ros2ai_demo.mp4
Overview slide deck: https://raw.githack.com/fujitatomoya/ros2ai/rolling/doc/overview.html
--->

---

# [Service Load-Balancing (PoC)](https://github.com/barry-Xu-2018/ros2_load_balancing_service/)

- ROS 2 service load-balancing in application layer without protocol change.
- Support multiple service servers on the same service path to have robustness and load-balancing mechanism.
- Scale / Offload ROS 2 service server/client application with remapping but code modification.

<!---
Comment Here
--->

---

![bg 80%](https://github.com/Barry-Xu-2018/ros2_load_balancing_service/blob/main/doc/img/design.png?raw=true)

<!---
Comment Here
--->

---

# What's Next: [Makoa Mata-mata](https://docs.ros.org/en/rolling/Releases/Release-Makoa-Mata-mata.html)

13th ROS 2 release, planned on **May 23rd, 2027** (World Turtle Day), standard release.

***"Less is More"***: this release is not about adding more, it is about removing what slows you down.

- **Less Time in CI / Release**: automated check, less human gatekeeping.
- **Less Overhead**: fewer allocations, fewer copies.
- **Less Guesswork**: declarative graph descriptions, deterministic bringup, more canonical examples for Physical AI.

<!---
From "The State of ROS" at ROSCon 2026 https://vimeo.com/1233908511
Tentative target platforms: Ubuntu 26.04, RHEL 10 and Windows 11.
Declarative graph description is the work of the ROSGraph WG.
The development is already happening in Rolling Ridley, so this is where the new contributors can join today.
--->

---

# Where to Go from Here

1. Install [Lyrical Luth](https://docs.ros.org/en/rolling/Get-Started/Installation.html) on Ubuntu 26.04.
2. Follow [First Steps with ROS](https://docs.ros.org/en/rolling/First-Steps.html) learning path.
3. Run the [demos](https://github.com/ros2/demos), look into them with `ros2` command line.
4. Ask on [Robotics Stack Exchange](https://robotics.stackexchange.com/) and [Zulip](https://openrobotics.zulipchat.com/).
5. Join a [Working Group](https://docs.ros.org/en/rolling/The-ROS2-Project/Governance.html#working-groups-wgs) meeting, just to listen.
6. Review a pull request ☕

**Let's join us !!!** 🚀

<!---
Summary for the new users. One step per week is a good pace.
--->

---

# Reference

- [ROS 2 Documentation](https://docs.ros.org/) / [About ROS](https://docs.ros.org/en/rolling/About-ROS.html) / [First Steps](https://docs.ros.org/en/rolling/First-Steps.html)
- [Governance](https://docs.ros.org/en/rolling/The-ROS2-Project/Governance.html) / [Open Source Robotics Alliance](https://osralliance.org/) / [Physical AI SIG](https://physical-ai.ros.org/)
- [Distributions](https://docs.ros.org/en/rolling/Releases.html) / [Lyrical Luth Release Note](https://docs.ros.org/en/rolling/Releases/Release-Lyrical-Luth.html)
- [ROSCon 2026 Recordings](https://discourse.openrobotics.org/t/recordings-now-available-for-roscon-global-2026-in-toronto/59071) / [The State of ROS](https://vimeo.com/1233908511)
- [ROSCon JP 2022 Keynote](https://roscon.ros.org/jp/2022/presentations/1a.pdf)
- [Why ROS 2?](https://design.ros2.org/articles/why_ros2.html) / [ROS 2 Design](https://design.ros2.org/) / [REPs](https://reps.openrobotics.org/)
- [Micro-ROS](https://micro.ros.org/)

<!---
Comment here
--->
