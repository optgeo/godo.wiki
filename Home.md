# godo
Project Godo (合同計画): shared in-house object storage PoC

![social preview image](https://repository-images.githubusercontent.com/546282618/c61963a5-3f26-4e24-88c8-6fd556090fce)

## Vision, Mission, and Values
### Project vision
We need 100 times bigger, 100 times slower, and a little bit cheaper single storage to work with point-cloud data and 3D city models. 

### Project mission
Let's have object storage in-house using [MinIO, Enterprise Grade Open Source Object Storage](https://min.io/). 

### Project values
- We prefer open collaboration.
- It's easier to ask for forgiveness than it is to get permission.

### Project target
- Practical 30TB in-house object storage before 2023-10.
- Practical 500TB in-house object storage before 2024-10.

## Hardware arrangement
![godo](https://user-images.githubusercontent.com/18297/194972079-c0f9ccfb-fd9d-4948-b245-39aadeaf7a89.jpg)

### Raspberry Pi 4B
- `m347` ([  ].[  ].[  ].90) - as a `minio` server
- `m356` ([  ].[  ].[  ].91)
- `m358` ([  ].[  ].[  ].92) - tentatively labelled 'AP'

We installed `Raspberry Pi OS Lite (64-bit)` with telemetry disabled. This means we use the `aarch64` system. 

### USB HDD (IO DATA HDCL-UT2.0K)
- `GODO1` as `/dev/sda` -> `/home/pi/minio/godo1`
- `GODO2` as `/dev/sdb` -> `/home/pi/minio/godo2`
- `GODO3` as `/dev/sdc` -> `/home/pi/minio/godo3`
- `GODO4` as `/dev/sdd` -> `/home/pi/minio/godo4`

MinIO strongly recommends direct-attached JBOD arrays with XFS-formatted disks. We needed to install `xfsprogs` for tools such as `mkfs.xfs`.

## Set-up tips
### Install `minio`


```zsh
wget https://dl.min.io/server/minio/release/linux-arm64/minio
chmod +x minio
sudo mv minio /usr/local/bin
```

`minio` was 94MB. 

### Install `mc`
Because we use `aarch64` system, we download the tool from `linux-arm64` directory.

```zsh
wget https://dl.min.io/client/mc/release/linux-arm64/mc
chmod +x mc
sudo mv mc /usr/local/bin
```

`mc` was 22MB.

### Static IP configuration
```zsh
sudo vi /etc/dhcpcd.conf
sudo ifconfig eth0 down
sudo ifconfig eth0 up
```

We changed/added the following settings for `eth0`:

```
interface eth0
static ip_adddress=[  ].[  ].[  ].90/24
static routers=[  ].[  ].[  ].254
static domain_name_servers=[  ].[  ].[  ].10 8.8.8.8 fd51:42f8:caae:d92e::1
```

### Format the disk
```zsh
sudo fdisk -l
sudo mkfs.xfs -f /dev/sda -L GODO1
...
```

### Other software added to the system
- `tmux`
- `ruby`
- `pdal`
- `gdal-bin`

## Fine print
### About this project
This is a part of UN Open GIS Initiative DWG7 Objective 2: "Operationalize GSI vector tiles in distributed hosting environments".

### About the social preview image
It is [Piriform storage jar](https://www.metmuseum.org/art/collection/search/548650) from The Met Collection.

### About the name
Godo (合同) means joint, combined, or united in the Japanese language. For example, a government complex is 合同庁舎 (godochosha) in Japanese.
