Because mmm runs commands, it can do anything commands can do. Here are some ideas to get you started.

## Basic Go project

```toml
version = "0.1"
command.build = "go build"
command.test  = "go test"
command.run   = "go run ."
```

## Node backend and SPA frontend

```toml
version = "0.1"
command.install = "npm install"
command.lint    = "npx eslint"
command.parcel  = "npx parcel"
[command.serve]
execution = "parallel"
scripts   = [
    "parcel client/index.html",
    "node backend/index.js"
]
```