![clusterfuck](./clusterfuck.jpeg)

## Hardware

| Node    | Role          | Machine                       | CPU                    | RAM        | GPU                              |
| ------- | ------------- | ----------------------------- | ---------------------- | ---------- | -------------------------------- |
| `dusty` | control plane | ASRock Fatal1ty X370 Gaming X | Ryzen 5 2600 (6c/12t)  | 64 GB DDR4 | Intel Arc Pro B50 16 GB (SR-IOV) |
| `wonky` | control plane | ASUS Prime B550-Plus          | Ryzen 7 5700X (8c/16t) | 32 GB DDR4 | Intel Arc Pro B50 16 GB (SR-IOV) |
| `tiny`  | control plane | Minisforum MS-01              | i9-12900H (6P+8E, 20t) | 64 GB DDR5 | Iris Xe iGPU                     |
| `janky` | worker        | ASUS Z97-K                    | i7-4790 (4c/8t)        | 32 GB DDR3 | —                                |
|         |               |                               | **56 threads**         | **192 GB** |                                  |

## Storage

| Node    | Boot disk           | Ceph OSDs                              | Ceph raw    |
| ------- | ------------------- | -------------------------------------- | ----------- |
| `dusty` | Micron 7450 960 GB  | 2× Intel D3-S4510 3.84 TB              | 7.0 TiB     |
| `wonky` | Micron 7450 960 GB  | 2× Intel D3-S4510 3.84 TB              | 7.0 TiB     |
| `tiny`  | Micron 7450 960 GB  | Samsung PM983 1.92 TB, WD SN750 500 GB | 2.2 TiB     |
| `janky` | WD Red SN700 500 GB | 2× Intel D3-S4510 3.84 TB              | 7.0 TiB     |
|         |                     | **8 OSDs, 3× replicated**              | **23 TiB**  |
