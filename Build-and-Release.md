# How to build / release new versions of EnvCLI.

## Prerequisites

 - Git
 - Docker for Windows/Linux/MacOS

## Checkout

```
git clone https://github.com/PhilippHeuer/EnvCLI.git
```

## Run the project (for testing)

```
envcli run go run src/* <commandHere>
```

## Build the binaries

```
envcli --env GOOS=windows --env GOARCH=386 run go build -o build/envcli_windows_386 src/*
envcli --env GOOS=windows --env GOARCH=amd64 run go build -o build/envcli_windows_amd64 src/*
envcli --env GOOS=linux --env GOARCH=386 run go build -o build/envcli_linux_386 src/*
envcli --env GOOS=linux --env GOARCH=amd64 run go build -o build/envcli_linux_amd64 src/*
envcli --env GOOS=darwin --env GOARCH=386 run go build -o build/envcli_darwin_386 src/*
envcli --env GOOS=darwin --env GOARCH=amd64 run go build -o build/envcli_darwin_amd64 src/*
```

## How to release a new version

Upload the new binaries as new release on Bintray, make sure github has the same tag since github is used as source to determinate the latest version.
