# LXC ID Mapping Calculator

## English

### Overview

This is a web-based calculator for generating LXC unprivileged container ID mapping configurations. It simplifies the process of calculating and managing user and group ID (UID/GID) mappings between host systems and LXC containers.

### Purpose

When running unprivileged LXC containers, you need to map container IDs to host IDs. This calculator:
- Generates correct `lxc.idmap` configuration entries for `/etc/pve/lxc/[ID].conf`
- Calculates the required subuid and subgid entries for `/etc/subuid` and `/etc/subgid`
- Handles both single and multiple non-contiguous ID mappings
- Automatically fills gaps in ID ranges to ensure all container IDs are mapped

### Key Features

1. **Multiple Mapping Support**: Add multiple UID/GID mappings for non-contiguous ID ranges
2. **Automatic Gap Filling**: Automatically allocates unmapped container IDs to the 100000+ range on the host
3. **Complete Output**: Generates all necessary configuration lines in one go
4. **Clear Output Format**: Shows which entries are explicit mappings vs. gap ranges

### Algorithm Explanation

#### Core Concept

The calculator works with 65536 possible IDs (0-65535). It maps container IDs to host IDs, filling any unmapped ranges (gaps) automatically.

#### Algorithm Steps

1. **Sort Mappings**: Sort all explicit mappings by container ID
2. **Fill Gaps Before Each Mapping**: 
   - Identify gaps between 0 and the first explicit mapping
   - Map these gap IDs to `100000 + container_id` on the host
3. **Add Explicit Mappings**: Add each explicitly defined ID mapping
4. **Fill Final Gap**: Map remaining IDs from the last mapping to 65535

#### Gap Mapping Rule

All unmapped container IDs use the formula:
```
Container ID → 100000 + Container ID (on host)
```

This avoids conflicts with normal host user IDs (typically 1000+) and follows Linux conventions for sub-UID/GID allocation.

### Example

For a single mapping: `Container UID 1000 → Host UID 1000`

**Generated Configuration:**
```
lxc.idmap: u 0 100000 1000       # Gap: IDs 0-999 → Host 100000-100999
lxc.idmap: u 1000 1000 1         # Explicit: ID 1000 → Host 1000
lxc.idmap: u 1001 101001 64535   # Gap: IDs 1001-65535 → Host 101001-166535
```

**Generated subuid entry:**
```
root:1000:1          # Explicit mapping range
root:100000:1000     # Gap range (IDs 0-999)
root:101001:64535    # Gap range (IDs 1001-65535)
```

### Important Notes

1. **ID 0 (root) Mapping**: The container's root (ID 0) must be mapped to some non-zero host ID for security. It's automatically mapped to `100000` in the first gap.

2. **No Overlaps**: Ensure that explicitly defined host IDs don't conflict with each other. The calculator doesn't validate this - you must ensure mappings are correct.

3. **Gap Range (100000+)**: These are automatically allocated and should exist on the host. Add them to `/etc/subuid` and `/etc/subgid`.

4. **Configuration Order**: The `/etc/pve/lxc/[ID].conf` entries should be added in the order shown. LXC processes them sequentially.

5. **Host Permissions**: The host must have the corresponding subuid/subgid ranges allocated before the container can start.

### Usage

1. Open `lxc_idmap_calculator.html` in a web browser
2. Enter your desired UID mappings (container ID → host ID)
3. Enter your desired GID mappings (container ID → host ID)
4. Click "Generate Configuration"
5. Copy the output to the respective host files:
   - `/etc/pve/lxc/[container_id].conf` for lxc.idmap entries
   - `/etc/subuid` for uid mappings
   - `/etc/subgid` for gid mappings

---

## 中文

### 概述

这是一个基于网页的LXC非特权容器ID映射配置生成器。它简化了计算和管理主机系统与LXC容器之间用户和组ID (UID/GID) 映射的过程。

### 用途

运行非特权LXC容器时，需要将容器ID映射到主机ID。本计算器可以：
- 生成正确的 `lxc.idmap` 配置条目，用于 `/etc/pve/lxc/[ID].conf`
- 计算 `/etc/subuid` 和 `/etc/subgid` 中所需的项目
- 处理单个和多个非连续ID映射
- 自动填充ID范围中的间隙，确保所有容器ID都被映射

### 主要特性

1. **多重映射支持**：支持多个UID/GID映射用于非连续ID范围
2. **自动填充间隙**：自动将未映射的容器ID分配到主机的100000+范围
3. **完整输出**：一次性生成所有必要的配置行
4. **清晰的输出格式**：清楚地显示哪些是显式映射，哪些是填充范围

### 算法说明

#### 核心概念

计算器使用65536个可能的ID (0-65535)。它将容器ID映射到主机ID，自动填充任何未映射的范围(间隙)。

#### 算法步骤

1. **排序映射**：按容器ID对所有显式映射进行排序
2. **填充每个映射前的间隙**：
   - 识别0和第一个显式映射之间的间隙
   - 将这些间隙ID映射到主机上的 `100000 + 容器ID`
3. **添加显式映射**：添加每个明确定义的ID映射
4. **填充最终间隙**：将从最后一个映射到65535的ID进行映射

#### 间隙映射规则

所有未映射的容器ID使用以下公式：
```
容器 ID → 100000 + 容器 ID（在主机上）
```

这避免了与普通主机用户ID (通常为1000+) 的冲突，并遵循Linux关于子UID/GID分配的惯例。

### 示例

对于单个映射：`容器 UID 1000 → 主机 UID 1000`

**生成的配置：**
```
lxc.idmap: u 0 100000 1000       # 间隙：ID 0-999 → 主机 100000-100999
lxc.idmap: u 1000 1000 1         # 显式映射：ID 1000 → 主机 1000
lxc.idmap: u 1001 101001 64535   # 间隙：ID 1001-65535 → 主机 101001-166535
```

**生成的subuid条目：**
```
root:1000:1          # 显式映射范围
root:100000:1000     # 间隙范围 (ID 0-999)
root:101001:64535    # 间隙范围 (ID 1001-65535)
```

### 重要注意事项

1. **ID 0 (root) 映射**：出于安全考虑，容器的root (ID 0) 必须映射到某个非零主机ID。它会自动映射到第一个间隙中的 `100000`。

2. **无重叠**：确保明确定义的主机ID之间不存在冲突。计算器不会验证这一点 - 您必须确保映射正确。

3. **间隙范围 (100000+)**：这些是自动分配的，应该存在于主机上。将它们添加到 `/etc/subuid` 和 `/etc/subgid`。

4. **配置顺序**：`/etc/pve/lxc/[ID].conf` 中的条目应按显示的顺序添加。LXC按顺序处理它们。

5. **主机权限**：主机必须分配相应的subuid/subgid范围，容器才能启动。

### 使用方法

1. 在网络浏览器中打开 `lxc_idmap_calculator.html`
2. 输入您需要的UID映射 (容器ID → 主机ID)
3. 输入您需要的GID映射 (容器ID → 主机ID)
4. 点击"Generate Configuration"
5. 将输出复制到相应的主机文件中：
   - `/etc/pve/lxc/[container_id].conf` - lxc.idmap条目
   - `/etc/subuid` - uid映射
   - `/etc/subgid` - gid映射

---

## Technical Details / 技术细节

### lxc.idmap Format

Format: `lxc.idmap: <type> <container_id> <host_id> <range>`

- `type`: `u` for UID, `g` for GID
- `container_id`: Starting ID in the container
- `host_id`: Starting ID on the host to map to
- `range`: Number of consecutive IDs in this mapping

### subuid/subgid Format

Format: `username:start_id:count`

- `username`: Always `root` for container mappings
- `start_id`: Starting UID/GID on the host
- `count`: Number of IDs allocated

This allocates a range of IDs on the host that can be used for container ID mapping.

---

Generated by LXC ID Mapping Calculator
Reference: https://pve.proxmox.com/wiki/Unprivileged_LXC_containers
