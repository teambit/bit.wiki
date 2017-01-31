# Getting started
What is Bit and why did we build it

Reuse of code components across micro-services and repositories is a big problem.
When using code components, we are forced to create endless code duplications or reinvent the wheel every single time. Publishing micro-packages isn’t much of a solution either. Publishing them takes too much time and effort to become a fluent workflow. Micro packages are also hard to find and create external package dependencies. A new system is needed to handle reusable components. So we built Bit.

Bit is an open-source distributed code component manager.
Bit makes it possible to dynamically build larger things out of smaller components.
It enables you to get rid of code duplications without publishing packages. Exporting components (to your local, team or community scopes) takes seconds. Finding and reusing them anywhere is even simpler.

Bit is easy to use and only has a tiny footprint. Features such as isolated component environment make sure every component can be built and run anywhere. Other features like on-export dependency resolution boost performance without creating external dependencies. Bit’s scoping mechanism makes it possible to extract and reuse a component anywhere in less than 30 seconds. A smart functional search makes it easy to find components created by you, your team or the community and put them to use.

The best way to start is to create your first scope and export your first bit component.
It’s easy, give it a try.

---

## Installation

#### macOS

Homebrew - Bit can be installed via Homebrew package manager:

`brew install bit`

#### Debian/Ubuntu Linux

On Debian or Ubuntu Linux, you can install Bit via our Debian package repository. Configure it using this command

`curl http://104.154.76.155:8081/artifactory/api/gpg/key/public | sudo apt-key add -
sudo sh -c "echo 'deb http://104.154.76.155:8081/artifactory/bit-deb all main' >> /etc/apt/sources.list"`

Then simply install using

`sudo apt-get update && sudo apt-get install bit`

#### CentOS / Fedora / RHEL

On CentOS, Fedora and RHEL, you can install Bit via our RPM package repository.

`sudo wget http://assets.bitsrc.io/bitsrc.repo -O /etc/yum.repos.d/bitsrc.repo`

Then simply install using

`sudo yum install bit`

#### Windows
There are two installation methods for Windows.
1. **Download installer** - You can download a msi file and run it.
Installation can be found [here](http://104.154.76.155:8081/artifactory/bit-msi/bit-0.1.1-unsigned.msi).
2. **Chocolatey** - Bit can be installed via Chocolatey:

    `choco install bit`

#### Other

##### NPM 

If you have NPM installed, you can use it to install Bit:

`npm install --global bit`

##### Yarn

If you have Yarn installed, you can use it to install Bit:

`Yarn global add bit`

---

## Typical Bit Workflows

### Creating your first component

Using Bit to create a local scope for your project.
1. Open a terminal app, browse to your project folder and type: 

    `bit init`

    This generates Bit’s configuration file named bit.json and a .bit directory (which you should add to your .gitignore).
    Connect your computer to a remote Bit scope:

2. Create a Bit component:
    
    `bit create <component name>`

    This creates an implementation file in the [inline_components](artifacts.md) folder.

3. Write the component's code in the `impl.js` file created for the component.

4. Get the status of all components in your project using:

    `bit status`

    You'll see all components you have in your project, with it's location and status.

5. Install the `bit-node` module using [NPM](npmjs.org) or [Yarn](http://yarnpkg.com).

6. Require Bit in your code, and call the component:

    ```
    require('bit-node')

    bit(<component-name>)
    ```

    This module is used to resolve the name of the component, and call it from your code.

7. Commit the component to move it from `inline_components` to your [local scope](artifacts.md)

    `bit commit <component name>`

    By doing so you commit the changes from your development environment to Bit's staging area.
    This action extracts the component out of your project, and making it isolated to be ready to distribute.


8. Issue another status command to view the changes:

    `bit status`

9. Connect the project's local scope to a [remote scope](artifacts.md)

    `bit remote add <remove name>`

    Remote scopes can be self hosted, or created in [BitSrc](https://bitsrc.io).

10. Now you can export the component to the remote scope.

    `bit export <component name> <remote scope>`

    This publish your isolated component to the remote server, making it usable by other team members across repositories:

### Editing and Updating Components

First, a few notes about verioning - Bit doesn’t use semantic versioning. Instead, it supports only incremented component versioning.
For example, the first version of a component will be 1, the second will be 2 and so forth.

Bit components are a part of your code and workflow, so you can edit your Bit components inline.

1. Move the component to the inline_bits folder:
    
    `bit modify <component name>`

    This command moves the component from the isolated list of components to become an integral part of your project.
    Edit the component as much as you like.

2. Commit the changes you have made to the component to your staging area.

    `bit commit <component name>`

3. Now the component is ready to be updated to the remote scope. To do so, run this command:

    `bit export <component name> <remote scope>`

    Now your changes will be published to the remote scope as a new version for the same component.

### Setting a Bit scope

Every Bit server hosts a single scope (you can host multiple servers on the same machine/VM). All communication is done over SSH. You should already have everything set up for such access to your machine (public keys, firewall rules, etc...), and only focus on the specific requirements to host Bit.

Follow these steps to host your own server:

1. Create a directory on your machine.
    `mkdir ~/bit/utils`

2. Install Bit on the machine. (see install instructions)

3. Initialize a bare Bit scope in the new folder.

    `cd ~/bit/utils && bit init --bare`

4. In your own development machine, use the `remote` command to add the new remote scope to your project.

    `bit remote add <path to scope>`

Alternitevly you can use [BitSrc](https://bitsrc.io) to host as many public/private scopes as you want. [Click here](advanced.md) for additional instructions.