# BlueField-3 SOP: Install the BFB Bundle and Configure NIC Mode

## Part A: Install the BFB bundle

### Step 1: Enable and start the rshim service

```bash
systemctl enable --now rshim
```

### Step 2: Verify the rshim device

```bash
ls /dev/rshim0
```

```text
boot  console  misc  rshim
```

<img width="483" height="61" alt="image" src="https://github.com/user-attachments/assets/7554bb02-d8a0-4fcf-b14f-1117beb8768f" />


### Step 3: Check the rshim status

```bash
cat /dev/rshim0/misc
```

### Step 4: Download the BFB bundle

```bash
wget https://content.mellanox.com/BlueField/BFBs/Ubuntu24.04/bf-bundle-3.5.0-89_26.07_ubuntu-24.04_prod.bfb
```

### Step 5: Install the BFB bundle

```bash
bfb-install --bfb bf-bundle-3.5.0-89_26.07_ubuntu-24.04_prod.bfb --config /root/bf.cfg --rshim rshim0
```

## Part B: Configure NIC mode

### Step 1: Note down the current version before the upgrade

```bash
ethtool -i <interface name1>
ethtool -i <interface name2>
```

Example for `ens136f0np0`: firmware `32.47.3576` before the upgrade, `32.50.1002` after:
<img width="938" height="589" alt="image" src="https://github.com/user-attachments/assets/fb212e86-ff36-4e8f-9912-3c65b54186bf" />


### Step 2: Start MST

```bash
mst start
```


<img width="1265" height="166" alt="image" src="https://github.com/user-attachments/assets/899249bb-79d6-424d-98d3-5a9274d8907d" />


### Step 3: Query the current CPU model

```bash
mlxconfig -d /dev/mst/mt41692_pciconf0 -e q | grep -E 'INTERNAL_CPU_MODEL|INTERNAL_CPU_OFFLOAD'
mlxconfig -d /dev/mst/mt41692_pciconf0.1 -e q | grep -E 'INTERNAL_CPU_MODEL|INTERNAL_CPU_OFFLOAD'
```

<img width="1138" height="91" alt="image" src="https://github.com/user-attachments/assets/fc5f3e4a-38e9-45c6-b031-2ce32b2414d2" />



### Step 4: Set NIC mode

```bash
mlxconfig -d /dev/mst/mt41692_pciconf0 s INTERNAL_CPU_MODEL=1
mlxconfig -d /dev/mst/mt41692_pciconf0.1 s INTERNAL_CPU_MODEL=1
```

Answer `y` at `Apply new Configuration? (y/n)` for each device.

> [!NOTE]
> In this mode the device does not show `INTERNAL_CPU_OFFLOAD_ENGINE` in the query; only `INTERNAL_CPU_MODEL` appears.

<img width="1258" height="507" alt="image" src="https://github.com/user-attachments/assets/12a841f7-e9bc-4ae8-8dc9-eab180488cbb" />


### Step 5: Power cycle the server

Post-reboot checks:

```bash
rdma link show
uptime
ip -br a
```

<img width="938" height="531" alt="image" src="https://github.com/user-attachments/assets/6f6150be-2547-4c0d-80fd-bcd8fbe49f52" />

#### Post-reboot checks:

<img width="938" height="531" alt="image" src="https://github.com/user-attachments/assets/de3b61f0-d550-4d4d-92bb-067b070083ad" />



### Step 6: Start MST and query the device

```bash
mst start
mlxconfig -d /dev/mst/mt41692_pciconf0 -e q | grep -E 'INTERNAL_CPU_MODEL|INTERNAL_CPU_OFFLOAD'
mlxconfig -d /dev/mst/mt41692_pciconf0.1 -e q | grep -E 'INTERNAL_CPU_MODEL|INTERNAL_CPU_OFFLOAD'
```

<img width="1723" height="156" alt="image" src="https://github.com/user-attachments/assets/8b8eff86-a4a3-44c5-9697-e88e4412cfc7" />

<img width="1530" height="67" alt="image" src="https://github.com/user-attachments/assets/2e7921e8-defe-4b39-a337-67a3fd712dfd" />


### Step 7: Disable the offload engine

`INTERNAL_CPU_MODEL` should be `EMBEDDED_CPU(1)`. If `INTERNAL_CPU_OFFLOAD_ENGINE` is still `ENABLED(0)`, run:

```bash
mlxconfig -d /dev/mst/mt41692_pciconf0 s INTERNAL_CPU_OFFLOAD_ENGINE=1
mlxconfig -d /dev/mst/mt41692_pciconf0.1 s INTERNAL_CPU_OFFLOAD_ENGINE=1
```

Answer `y` at `Apply new Configuration? (y/n)` for each device.


<img width="1746" height="668" alt="image" src="https://github.com/user-attachments/assets/d4d4e560-4d79-4576-a226-7d5cb7ee96c7" />


### Step 8: Power cycle the server again

<img width="938" height="609" alt="image" src="https://github.com/user-attachments/assets/dcd96fb7-67c9-4363-be4b-53d33f8baac4" />



### Step 9: Verify the configuration

After the power cycle, run the queries from Step 6 and `rdma link show`:

```bash
mst start
mlxconfig -d /dev/mst/mt41692_pciconf0 -e q | grep -E 'INTERNAL_CPU_MODEL|INTERNAL_CPU_OFFLOAD'
mlxconfig -d /dev/mst/mt41692_pciconf0.1 -e q | grep -E 'INTERNAL_CPU_MODEL|INTERNAL_CPU_OFFLOAD'
rdma link show
```

Check that both devices show `INTERNAL_CPU_MODEL` as `EMBEDDED_CPU(1)` and `INTERNAL_CPU_OFFLOAD_ENGINE` as `DISABLED(1)` in the last two columns (current and next boot), and that `mlx5_bond_0` appears in `rdma link show`:

```text
        INTERNAL_CPU_MODEL                  EMBEDDED_CPU(1)     EMBEDDED_CPU(1)     EMBEDDED_CPU(1)
*       INTERNAL_CPU_OFFLOAD_ENGINE         ENABLED(0)          DISABLED(1)         DISABLED(1)
...
link mlx5_bond_0/1 state ACTIVE physical_state LINK_UP netdev ens136f0np0
```

<img width="938" height="361" alt="image" src="https://github.com/user-attachments/assets/d6d1b0ed-bca6-4713-ba01-7df011b7386b" />


