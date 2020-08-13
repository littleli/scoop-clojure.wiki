# TL;DR guide to install Clojure and tools

## Install scoop

Open "Windows PowerShell" and type in:

```sh
iwr -useb get.scoop.sh | iex
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser -Force
```

## Install tools

Run following commands:

```sh
scoop bucket add extras
scoop bucket add java
scoop bucket add scoop-clojure https://github.com/littleli/scoop-clojure
scoop install git 7zip pshazz adoptopenjdk-lts-hotspot clojure leiningen clj-kondo vscode coreutils windows-terminal
```

Congratulations!

```sh
~ $ clj
Clojure 1.10.1
user=> (def greetings "Hello world!")
#'user/greetings
```