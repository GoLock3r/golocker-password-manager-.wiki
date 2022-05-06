- [About this project](#about-this-project)
- [Installation](#installation)
    - [Requirements](#requirements)
    - [Cloning and building Golocker](#cloning-and-building-golocker)
    - [Stopping and starting Golocker](#stopping-and-starting-golocker)
    - [Accessing Golocker](#accessing-golocker)
- [Getting Started](#getting-started)
    - [Creating a new user account](#creating-a-new-user-account)
    - [Logging in](#logging-in)
    - [Creating an entry](#creating-an-entry)
    - [Viewing entries](#viewing-entries)
    - [Modifying / deleting entries](#modifying--deleting-entries)
    - [Logging out](#logging-out)
- [Features & functionality](#features--functionality)

---

## About this project

Golocker is a self hosted and secure password / secret manager designed with flexibility in mind.

---

## Installation

#### Requirements

Golocker requires the following components before it can be installed:

* [Go]() (> 1.17.6)
* Github CLI
* [Mongo DB]() server (running on machine hosting Golocker)

#### Cloning and building Golocker

Run the following the following commands:

```git clone && cd golocker-password-manager-/pkg/ && go build .```

```sudo chmod +x server```

#### Stopping and starting Golocker

Golocker is run from the `server` executable created in the above steps (i.e. executing ```./server```)

*Note: this executable is created in the repository's `pkg/` directory.*

Golocker can be closed with `Ctrl+c`

#### Accessing Golocker

After following the above commands, Golocker should be running. To use Golocker, navigate to `http://localhost:8010/` if running locally or `http://<server's IP here>:8010/` (without < & > characters) if Golocker is running on a remote server.

---

## Getting Started

#### Creating a new user account

Before you can begin using Golocker's features, you must first create an account. You can do so by navigating to

#### Logging in 

#### Creating an entry

#### Viewing entries

#### Modifying / deleting entries

#### Logging out

---

## Features & functionality