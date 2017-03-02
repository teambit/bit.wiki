#### macOS

Homebrew - Bit can be installed via Homebrew package manager:

`brew install bit`

#### Debian/Ubuntu Linux

On Debian or Ubuntu Linux, you can install Bit via our Debian package repository. Configure it using this command

```
curl https://bitsrc.jfrog.io/bitsrc/api/gpg/key/public | sudo apt-key add -
sudo sh -c "echo 'deb http://bitsrc.jfrog.io/bitsrc/bit-deb all main' >> /etc/apt/sources.list"
```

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

    Installation can be found [here](https://api.bitsrc.io/release/msi/latest).

2. **Chocolatey** - Bit can be installed via Chocolatey:

    `choco install bit`

#### Other

##### NPM 

If you have NPM installed, you can use it to install Bit:

`npm install --global bit-bin`

##### Yarn

If you have Yarn installed, you can use it to install Bit:

`yarn global add bit-bin`