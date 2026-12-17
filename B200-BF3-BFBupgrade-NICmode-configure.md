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

![ls /dev/rshim0 output](images/image1.png)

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

![ethtool -i before and after the firmware upgrade](images/image2.png)

### Step 2: Start MST

```bash
mst start
```

### Step 3: Query the current CPU model

```bash
mlxconfig -d /dev/mst/mt41692_pciconf0 -e q | grep -E 'INTERNAL_CPU_MODEL|INTERNAL_CPU_OFFLOAD'
mlxconfig -d /dev/mst/mt41692_pciconf0.1 -e q | grep -E 'INTERNAL_CPU_MODEL|INTERNAL_CPU_OFFLOAD'
```

### Step 4: Set NIC mode

```bash
mlxconfig -d /dev/mst/mt41692_pciconf0 s INTERNAL_CPU_MODEL=1
mlxconfig -d /dev/mst/mt41692_pciconf0.1 s INTERNAL_CPU_MODEL=1
```

Answer `y` at `Apply new Configuration? (y/n)` for each device.

> [!NOTE]
> In this mode the device does not show `INTERNAL_CPU_OFFLOAD_ENGINE` in the query; only `INTERNAL_CPU_MODEL` appears.

![Query and set INTERNAL_CPU_MODEL=1 on both ports](images/image3.png)

### Step 5: Power cycle the server

Post-reboot checks:

```bash
rdma link show
uptime
ip -br a
```

![Post-reboot checks: rdma link show, uptime, ip -br a](images/image4.png)

### Step 6: Start MST and query the device

```bash
mst start
mlxconfig -d /dev/mst/mt41692_pciconf0 -e q | grep -E 'INTERNAL_CPU_MODEL|INTERNAL_CPU_OFFLOAD'
mlxconfig -d /dev/mst/mt41692_pciconf0.1 -e q | grep -E 'INTERNAL_CPU_MODEL|INTERNAL_CPU_OFFLOAD'
```

### Step 7: Disable the offload engine

`INTERNAL_CPU_MODEL` should be `EMBEDDED_CPU(1)`. If `INTERNAL_CPU_OFFLOAD_ENGINE` is still `ENABLED(0)`, run:

```bash
mlxconfig -d /dev/mst/mt41692_pciconf0 s INTERNAL_CPU_OFFLOAD_ENGINE=1
mlxconfig -d /dev/mst/mt41692_pciconf0.1 s INTERNAL_CPU_OFFLOAD_ENGINE=1
```

Answer `y` at `Apply new Configuration? (y/n)` for each device.

![Set INTERNAL_CPU_OFFLOAD_ENGINE=1 on both ports](images/image5.png)

### Step 8: Power cycle the server again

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

![Final check: offload engine disabled and mlx5_bond_0 active](images/image6.png)

