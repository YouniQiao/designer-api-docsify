# OH_UDMF_VirtualItem

```c
typedef struct OH_UDMF_VirtualItem OH_UDMF_VirtualItem
```

## Overview

Describes a virtual file or virtual directory node. A virtual file tree can contain a maximum of 4096 nodes, including the root node, all directories, and file nodes. The depth of the root node is 0, and the depth of subnodes is increased by 1 layer by layer. The maximum depth is 64.

<!--Device-typedef struct OH_UDMF_VirtualItem OH_UDMF_VirtualItem--><!--Device-typedef struct OH_UDMF_VirtualItem OH_UDMF_VirtualItem-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 26.1.0

**Related module**: [UDMF](capi-arkdata-udmf.md)

**Header file**: [uds.h](capi-uds-h.md)

