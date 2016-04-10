# Background

Basically I'd like to host the website on a physical hardware server and for this purpose I'm going to use `Scaleway` at https://www.scaleway.com. They're providing pretty cheap and fast physical machine, a C1 server with 4x cores, 2 GByte of memory and a decent internet connection. The C1 server is running on a ARMv7 CPU.

## Step 1: sign up at Scaleway (or ask for an invitation)

Currently you have to ask for an invitation through this form https://www.scaleway.com/invite/.

## Step 2: install the Scaleway CLI on Mac OS X

All the details can be found at the Scaleway GitHug repo https://github.com/scaleway/scaleway-cli, so I'll just summarise the essential steps here to get started.
```
brew tap scaleway/scaleway
brew install scaleway/scaleway/scw --HEAD
```

Check if the `scw` tool is running.
```
scw --version
scw version v1.5.0, build v1.5.0
```

That's all to access the Scaleway machine via a CLI tool and now we're able to automate the machine deployment and the update process of our website and server programs.