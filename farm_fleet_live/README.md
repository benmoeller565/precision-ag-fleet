# FarmFleetLive

To start your Phoenix server:

* Run `mix setup` to install and setup dependencies
* Start Phoenix endpoint with `mix phx.server` or inside IEx with `iex -S mix phx.server`

Now you can visit [`localhost:4000`](http://localhost:4000) from your browser.

Ready to run in production? Please [check our deployment guides](https://phoenix.hexdocs.pm/deployment.html).

## Learn more

* Official website: https://www.phoenixframework.org/
* Guides: https://phoenix.hexdocs.pm/overview.html
* Docs: https://phoenix.hexdocs.pm
* Forum: https://elixirforum.com/c/phoenix-forum
* Source: https://github.com/phoenixframework/phoenix


Precision Agriculture Fleet Simulation
CSC 461 Final Project
Author
Benjamin Moeller

Project Track
Track 1 – Learning a New Programming Language

Project Description
This project is a simulation of a precision agriculture fleet management system built using Elixir, OTP, Phoenix, and Phoenix LiveView. The purpose of the project is to demonstrate how a large fleet of autonomous farm vehicles can be managed, monitored, and coordinated in real time.

Each vehicle is implemented as its own Elixir process and is managed through OTP supervision. Vehicles can be assigned tasks, consume battery power, move to task locations, and recover from failures. The application includes a LiveView dashboard that displays vehicle information such as battery levels, positions, capabilities, current tasks, and status updates.

The project was created to explore Elixir's process-based architecture, fault tolerance features, and ability to support real-time applications. The final application demonstrates task dispatching, vehicle simulation, supervision trees, and live status monitoring through a web dashboard. 【1-756cad|1】

Technologies Used
Elixir
OTP
GenServer
DynamicSupervisor
Phoenix Framework
Phoenix LiveView
Phoenix PubSub
ExUnit
These technologies were selected to explore Elixir's concurrency and fault-tolerance features while building a realistic fleet simulation application. 【1-756cad|1】

Required Software
Before running the project, install:

Erlang/OTP
Elixir
Phoenix Framework
Git
Recommended versions:

Erlang/OTP 29
Elixir 1.20+
Phoenix LiveView
Dependencies
Install project dependencies:

mix deps.get
Compile the application:

mix compile
Setup Instructions
Clone the repository:

git clone https://github.com/benmoeller565/precision-ag-fleet.git
Navigate to the project:

cd precision-ag-fleet/farm_fleet_live
Install dependencies:

mix deps.get
Compile the project:

mix compile
Running the Application
Start the Phoenix server:

iex.bat -S mix phx.server
Open the dashboard in a web browser:

http://localhost:4000
The dashboard provides real-time information about the simulated fleet, including vehicle status, battery levels, current tasks, capabilities, and positions. 【2-7d9af0】【3-a700a9】

Project Features
Vehicle process management using GenServer
DynamicSupervisor fleet management
Capability-based task assignment
Battery tracking and consumption
Vehicle movement simulation
Fault tolerance through OTP supervision
Real-time Phoenix LiveView dashboard
Automatic status updates
Fleet monitoring and management
ExUnit testing
【1-756cad|2】 【2-7d9af0】【3-a700a9】

GitHub Repository
https://github.com/benmoeller565/precision-ag-fleet

Repository Structure
farm_fleet_live
│
├── assets
├── config
├── lib
│   ├── vehicle.ex
│   ├── vehicle_supervisor.ex
│   ├── dispatcher.ex
│   ├── task.ex
│   ├── field.ex
│   └── demo_runner.ex
│
├── test
├── priv
└── README.md
