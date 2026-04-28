<head></head><h1 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">ROS2 DDS Performance Tuning — Fixing GUI &amp; Topic Lag</h1><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Overview</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">If you experience any of the following in ROS2, the root cause is likely the default DDS (Data Distribution Service) middleware:</p><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li>RTAB-Map GUI feels sluggish or freezes</li><li>RViz rendering lags behind sensor data</li><li><code>ros2 topic hz</code><span class="Apple-converted-space"> </span>reports lower-than-expected frequency</li><li>Camera, LiDAR, or IMU topics have noticeable delay</li><li>Nodes take a long time to discover each other</li></ul><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">This is a<span class="Apple-converted-space"> </span><strong>ROS2-wide issue</strong>, not specific to RTAB-Map. DDS is the underlying communication layer for all ROS2 nodes and topics, so fixing it improves performance across all sensors and tools.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Why This Happens</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">ROS2 ships with<span class="Apple-converted-space"> </span><strong>Fast DDS</strong><span class="Apple-converted-space"> </span>as its default middleware. Fast DDS works well for general use, but struggles with:</p><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li>High-bandwidth data streams (point clouds, images)</li><li>Multiple sensors publishing simultaneously</li><li>Large message sizes causing OS-level receive buffer overflow</li></ul><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Switching to<span class="Apple-converted-space"> </span><strong>Cyclone DDS</strong><span class="Apple-converted-space"> </span>resolves most of these issues, and is officially recommended by the RTAB-Map maintainers.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Fix 1: Switch to Cyclone DDS</h2><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Step 1 — Install Cyclone DDS</h3><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code class="language-bash">sudo apt install ros-$ROS_DISTRO-rmw-cyclonedds-cpp
</code></pre><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Step 2 — Enable it</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Temporary</strong><span class="Apple-converted-space"> </span>(applies to current terminal session only):</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code class="language-bash">export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
</code></pre><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Permanent</strong><span class="Apple-converted-space"> </span>(recommended — add to<span class="Apple-converted-space"> </span><code>~/.bashrc</code>):</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code class="language-bash">echo "export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp" &gt;&gt; ~/.bashrc
source ~/.bashrc
</code></pre><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Step 3 — Verify</h3><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code class="language-bash">echo $RMW_IMPLEMENTATION
# Expected output: rmw_cyclonedds_cpp
</code></pre><blockquote style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><p>⚠️<span class="Apple-converted-space"> </span><strong>Important</strong>: Every machine that runs ROS2 nodes must use the same DDS implementation. If your laptop uses Cyclone DDS but the robot uses Fast DDS, nodes will not discover each other.</p></blockquote><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Fix 2: Disable Multicast (if router is being spammed)</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Cyclone DDS uses multicast by default for node discovery. On some networks (especially shared lab or competition networks), this can flood the router and cause additional lag.</p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Disable multicast by setting:</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code class="language-bash">export CYCLONEDDS_URI="&lt;Disc&gt;&lt;DefaultMulticastAddress&gt;0.0.0.0&lt;/&gt;&lt;/&gt;"
</code></pre><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Add to<span class="Apple-converted-space"> </span><code>~/.bashrc</code><span class="Apple-converted-space"> </span>to make permanent:</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code class="language-bash">echo 'export CYCLONEDDS_URI="&lt;Disc&gt;&lt;DefaultMulticastAddress&gt;0.0.0.0&lt;/&gt;&lt;/&gt;"' &gt;&gt; ~/.bashrc
source ~/.bashrc
</code></pre><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Fix 3: Increase OS Receive Buffer Size</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">When publishing large messages (point clouds, camera images), the OS-level network receive buffer can overflow, causing dropped or delayed messages.</p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Temporary</strong><span class="Apple-converted-space"> </span>(resets on reboot):</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code class="language-bash">sudo sysctl -w net.core.rmem_max=8388608 net.core.rmem_default=8388608
</code></pre><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Permanent</strong>:</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code class="language-bash">echo "net.core.rmem_max=8388608
net.core.rmem_default=8388608" | sudo tee /etc/sysctl.d/60-cyclonedds.conf
</code></pre><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Verification Commands</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">After applying fixes, use these commands to confirm topics are running at expected frequency:</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code class="language-bash"># Check RTAB-Map output topics
ros2 topic hz /rtabmap/odom
ros2 topic hz /rtabmap/cloud_map

# Check sensor input topics
ros2 topic hz /camera/image_raw
ros2 topic hz /scan
ros2 topic hz /imu/data

# Check RTAB-Map internal info
ros2 topic echo /rtabmap/info
</code></pre><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Normal expected frequencies:</p>
Topic | Expected Hz
-- | --
Camera image | 15–30 Hz
LiDAR scan | 10–20 Hz
IMU | 100–200 Hz
RTAB-Map odom | 10–30 Hz

<hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">References</h2><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><a href="https://github.com/introlab/rtabmap_ros">rtabmap_ros GitHub — ROS2 Setup Notes</a></li><li><a href="https://github.com/ros2/rmw_cyclonedds">ROS2 rmw_cyclonedds GitHub</a></li><li><a href="https://docs.ros.org/en/foxy/How-To-Guides/DDS-tuning.html">ROS2 DDS Tuning Guide</a></li></ul># ROS2 DDS Performance Tuning — Fixing GUI & Topic Lag

## Overview

If you experience any of the following in ROS2, the root cause is likely the default DDS (Data Distribution Service) middleware:

- RTAB-Map GUI feels sluggish or freezes
- RViz rendering lags behind sensor data
- `ros2 topic hz` reports lower-than-expected frequency
- Camera, LiDAR, or IMU topics have noticeable delay
- Nodes take a long time to discover each other

This is a **ROS2-wide issue**, not specific to RTAB-Map. DDS is the underlying communication layer for all ROS2 nodes and topics, so fixing it improves performance across all sensors and tools.

---

## Why This Happens

ROS2 ships with **Fast DDS** as its default middleware. Fast DDS works well for general use, but struggles with:

- High-bandwidth data streams (point clouds, images)
- Multiple sensors publishing simultaneously
- Large message sizes causing OS-level receive buffer overflow

Switching to **Cyclone DDS** resolves most of these issues, and is officially recommended by the RTAB-Map maintainers.

---

## Fix 1: Switch to Cyclone DDS

### Step 1 — Install Cyclone DDS

```bash
sudo apt install ros-$ROS_DISTRO-rmw-cyclonedds-cpp
```

### Step 2 — Enable it

**Temporary** (applies to current terminal session only):

```bash
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
```

**Permanent** (recommended — add to `~/.bashrc`):

```bash
echo "export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp" >> ~/.bashrc
source ~/.bashrc
```

### Step 3 — Verify

```bash
echo $RMW_IMPLEMENTATION
# Expected output: rmw_cyclonedds_cpp
```

> ⚠️ **Important**: Every machine that runs ROS2 nodes must use the same DDS implementation. If your laptop uses Cyclone DDS but the robot uses Fast DDS, nodes will not discover each other.

---

## Fix 2: Disable Multicast (if router is being spammed)

Cyclone DDS uses multicast by default for node discovery. On some networks (especially shared lab or competition networks), this can flood the router and cause additional lag.

Disable multicast by setting:

```bash
export CYCLONEDDS_URI="<Disc><DefaultMulticastAddress>0.0.0.0</></>"
```

Add to `~/.bashrc` to make permanent:

```bash
echo 'export CYCLONEDDS_URI="<Disc><DefaultMulticastAddress>0.0.0.0</></>"' >> ~/.bashrc
source ~/.bashrc
```

---

## Fix 3: Increase OS Receive Buffer Size

When publishing large messages (point clouds, camera images), the OS-level network receive buffer can overflow, causing dropped or delayed messages.

**Temporary** (resets on reboot):

```bash
sudo sysctl -w net.core.rmem_max=8388608 net.core.rmem_default=8388608
```

**Permanent**:

```bash
echo "net.core.rmem_max=8388608
net.core.rmem_default=8388608" | sudo tee /etc/sysctl.d/60-cyclonedds.conf
```

---

## Verification Commands

After applying fixes, use these commands to confirm topics are running at expected frequency:

```bash
# Check RTAB-Map output topics
ros2 topic hz /rtabmap/odom
ros2 topic hz /rtabmap/cloud_map

# Check sensor input topics
ros2 topic hz /camera/image_raw
ros2 topic hz /scan
ros2 topic hz /imu/data

# Check RTAB-Map internal info
ros2 topic echo /rtabmap/info
```

Normal expected frequencies:
| Topic | Expected Hz |
|---|---|
| Camera image | 15–30 Hz |
| LiDAR scan | 10–20 Hz |
| IMU | 100–200 Hz |
| RTAB-Map odom | 10–30 Hz |

---

## Optional: Ordered Log Output

To make RTAB-Map logs appear in the correct order alongside ROS2 logs, add to `~/.bashrc`:

```bash
export RCUTILS_LOGGING_USE_STDOUT=1
export RCUTILS_LOGGING_BUFFERED_STREAM=1
export RCUTILS_COLORIZED_OUTPUT=1  # Optional: colored logs
```

---

## Summary

| Fix | When to apply |
|---|---|
| Switch to Cyclone DDS | Always — apply by default |
| Disable multicast | If using shared/competition network |
| Increase buffer size | If publishing large sensor data (point clouds, images) |
| Ordered log output | If debugging with mixed RTAB-Map + ROS2 logs |

---

## References

- [[rtabmap_ros GitHub — ROS2 Setup Notes](https://github.com/introlab/rtabmap_ros)](https://github.com/introlab/rtabmap_ros)
- [[ROS2 rmw_cyclonedds GitHub](https://github.com/ros2/rmw_cyclonedds)](https://github.com/ros2/rmw_cyclonedds)
- [[ROS2 DDS Tuning Guide](https://docs.ros.org/en/foxy/How-To-Guides/DDS-tuning.html)](https://docs.ros.org/en/foxy/How-To-Guides/DDS-tuning.html)