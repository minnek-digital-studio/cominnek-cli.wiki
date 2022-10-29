Here you will see all you need to get the first version of Cominnek running on your machine for development and testing purposes.

## Prerequisites

- [go](https://go.dev/doc/go1.18) (1.18.x or higher)
- [git](https://git-scm.com/downloads)
- [git flow](https://github.com/Minnek-Digital-Studio/cominnek#git-flow)
- [task](https://taskfile.dev/#/installation)

## Installing
A step-by-step series of examples that tell you how to get a development env running

1. **Clone the repository**

```bash
git clone https://github.com/golang/go.git
```

2. **Install dependencies**

```bash
task deps
```

3. **Create the `private data` file**

We use a private data file to store sensitive data such as passwords and API keys. This file is not tracked by git, so you will need to create it yourself. The file should be named `config.priv.go` and should be placed in the `config` directory. The file should contain the following:


```go
package config

type IConfigPrivate struct {
	GithubClient	string
	EncryptKey 	string
}

var Private = IConfigPrivate{
	GithubClient: "GITHUB_CLIENT_ID",
	EncryptKey: "PRIVATE_ENCRYPT_KEY",
}
```

For the `PRIVATE_ENCRYPT_KEY` you can use a random string of 32 characters. You can use [this tool](https://www.browserling.com/tools/random-string) to generate a random string.

If in your development environment you want to use the GitHub API, you will need to create a GitHub OAuth application. You can do this by going to [create a new OAuth application](https://github.com/settings/applications/new). The `Homepage URL` should be `http://localhost:8080` and the `Authorization callback URL` should be `http://localhost:8080/auth/github/callback`. Once you have created the application, you can get the `Client ID` from the application settings page. You can then set the `GITHUB_CLIENT_ID` to the `Client ID` you got from Github.

4. **Run the application**

```bash
task run -- -v
```

5. **Start developing!**


## Building

To build the application, run the following command:

```bash
task build:prod
```

### Windows

To build the application for Windows you will need to install [inno setup](https://jrsoftware.org/isdl.php).
### Linux

To build the application for Linux you will need to install some additional dependencies:

```bash
sudo apt install build-essential binutils lintian debhelper dh-make devscripts
```