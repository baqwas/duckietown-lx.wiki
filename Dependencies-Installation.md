## Current Status (as of 2025-10-16) 

#### Completed 

| Status | Command | 
| :----- | :------ | 
| ✅ | sudo apt update | 
| ✅ | sudo apt install -y ca-certificates curl git git-lfs git-extras gnupg libfuse2 libnss3-tools pipx | 
| ✅ | pipx ensurepath | 

#### Inapplicable 

| Status | Command | 
| :----- | :------ | 
| 🚫 | sudo apt install open-vm-tools | 

#### Test 

```
$ pipx --version 
1.8.0 
```

#### Docker Engine and Docker Compose installation 

✅ 

```
sudo mkdir -m 0755 -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
echo \
    "deb [arch="$(dpkg --print-architecture)" signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
    "$(. /etc/os-release && echo "$VERSION_CODENAME")" stable" | \
    sudo tee /etc/apt/sources.list.d/docker.list > /dev/null 
```

```
sudo mkdir -m 0755 -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
echo \
    "deb [arch="$(dpkg --print-architecture)" signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
    "$(. /etc/os-release && echo "$VERSION_CODENAME")" stable" | \
    sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

✅ 

```
sudo apt update
sudo apt install containerd.io docker-buildx-plugin docker-ce docker-ce-cli docker-compose docker-compose-plugin
```

#### Docker Setup 

✅ 

```
$ sudo adduser `whoami` docker
Adding user `user1' to group `docker' ...
Adding user user1 to group docker
Done.
$ 
```

#### Generate an access token ✅ 

#### Checkpoint 


| Status | Command | 
| :----- | :------ | 
| ✅ | docker --version | 
| ✅ | docker buildx version | 
| ✅ | docker run hello-world | 

```
$ docker run hello-world 
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
17eec7bbc9d7: Pull complete 
Digest: sha256:6dc565aa630927052111f823c303948cf83670a3903ffa3849f1488ab517f891
Status: Downloaded newer image for hello-world:latest
Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.
To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash
Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/
For more examples and ideas, visit:
 https://docs.docker.com/get-started/
$ 
```

#### GitHub and Git LFS 

| Status | Command | 
| :----- | :------ | 
| ✅ | sudo apt update && sudo apt install git git-lfs git-extras | 
| ✅ | git config --global user.email "baqwas@yahoo.com" | 
| ✅ | git config --global user.name  "Matha Goram" | 

dts Installation ✅ 

Checkpoint 1 ✅ 

dts Setup ✅ 

Checkpoint ✅  

```
dts config docker credentials info 

```
2025-10-16 ... dts[3609] INFO Docker credentials:
	registry:   docker.io
	username:   baqwas
	password:   *********************************Ajs
$ 
```

<[home](https://github.com/baqwas/duckietown-lx/wiki)> <[prev](https://github.com/baqwas/duckietown-lx/wiki)>