#### macOS

Homebrew - Bit can be installed via Homebrew package manager:

`brew install ***`

#### Debian/Ubuntu Linux

On Debian or Ubuntu Linux, you can install Bit via our Debian package repository. Configure it using this command

```
curl ***c | sudo apt-key add -
sudo sh -c "echo '*** all main' >> /etc/apt/sources.list"
```

Then simply install using

`sudo apt-get update && sudo apt-get install bit`

#### CentOS / Fedora / RHEL

On CentOS, Fedora and RHEL, you can install Bit via our RPM package repository.

`sudo wget *** -O /etc/yum.repos.d/bitsrc.repo`

Then simply install using

`sudo yum install bit`

#### Windows
There are two installation methods for Windows.

1. **Download installer** - You can download a msi file and run it.

    Installation can be found [here](***t).

2. **Chocolatey** - Bit can be installed via Chocolatey:

    `choco install ***`

#### Other

##### NPM 

If you have NPM installed, you can use it to install Bit:

`npm install --global ***`

##### Yarn

If you have Yarn installed, you can use it to install Bit:

`Yarn global add ***`