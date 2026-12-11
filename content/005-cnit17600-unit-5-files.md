# CNIT 17600 · Unit 5 — Files

Review the five parts of Lecture 05 by following readings.dat from a pathname and record number to the blocks that hold its data.

## Key Concepts

### 1. Files and file systems

- A `file` is a logical unit of data, such as a byte stream or a collection of records. Its logical size counts the bytes available to the application. An extension suggests a format. The format defines the actual byte or record structure, and a file type association can select the default application.
- A `partition` is a range of device blocks. A `volume` is a logical storage unit that can hold a file system. Formatting establishes structures for names, metadata, and data allocation. Mounting makes an existing file system accessible at a location such as `/lab`.
- A `record` organizes data for an application. A `block` or `cluster` is a unit used by the file system to allocate space. A record may cross a block boundary. The unused bytes in an allocated final block are called `slack space`.
- A `journal` logs covered updates, marks a completed transaction with a commit, and checkpoints the changes to their final locations. Recovery skips incomplete transactions and can replay committed updates that still need to be applied.
- In the ext4 examples, `ordered` mode logs metadata and writes related data before the metadata commit. `writeback` logs metadata while allowing those data writes to occur later. `journal` mode logs metadata and file data. Recovery can replay committed, logged updates. Uncommitted changes and data still in application buffers can be lost.
- Choose a file system for host support, workload, integrity, and portability. Lecture examples include NTFS for Windows, ext4 for Linux, APFS for macOS, FAT32 or exFAT for compatible removable media, and ZFS for bulk storage with appropriate integrity and redundancy settings. Check each target device's format support and file-size limits. The firmware-readable boot partition can use a different format from the OS volume.

### 2. Directories, paths, and links

- A `directory` organizes named entries. An `absolute path` starts from a root, such as `/lab/week05/readings.dat` or `C:\Lab\Week05\readings.dat`. A `relative path` starts from the current directory. In the Unix-style example, `..` moves to the parent directory.
- In the Bash example, `PATH=/lab/bin:/usr/bin` makes Bash search those directories in order for a bare `analyze` command, assuming there is no alias, function, builtin, or cached result. `/usr/bin/analyze` specifies the executable by pathname.
- A `hard link` is another directory entry for the same file object. A `symbolic link` stores a target pathname. If that pathname disappears, the symbolic link can become dangling, while a surviving hard link still opens the file.
- A directory symlink can add a second route to the same directory. A cycle exists when following links can return to a directory already visited. A scanner can skip directory symlinks or track visited directory identities.
- A Windows `.lnk` shortcut is interpreted by the shell or a supporting application. A macOS alias is interpreted by Finder or a supporting application. Each mechanism has its own rules for locating a target after it moves.

### 3. File operations, protection, and access

- `Open` resolves the path, checks access, and obtains a handle. `Seek` sets the position in a seekable file. `Read` transfers bytes and advances the position. `Close` releases the handle.
- `Create` adds an entry for a new file. `Write` changes bytes and may extend the file. `Append` writes at the end. A same-file-system `rename` changes a name or directory location. `Unlink` removes a directory entry, while other names or open handles may keep the data accessible.
- For a regular file, Unix mode bits `r`, `w`, and `x` represent read, write, and execute permissions for the owner, group, and other users. An `ACL` can specify rights for named users or groups. A login establishes identity, and the access check determines which operation that identity may perform.
- File management resolves names, checks rights, and maps file bytes to storage. Device I/O communicates with storage hardware when necessary, such as on a cache miss. In `analyze readings.dat > summary.txt`, the shell connects the program's standard output to the output file.
- `Sequential access` visits records in order. `Random access` seeks to a known or calculated byte offset. With fixed-length records, zero-based numbering, and no header, `offset = record number × record length`. `Indexed access` uses a key to find a record locator. `ISAM` supports sequential processing and indexed lookup.

### 4. Block allocation and free space

- A `logical file block` is a position within the file. Its `volume block` is the storage location selected by the file system. Contiguous, linked, and indexed allocation preserve the same logical byte order.
- `Contiguous allocation` stores a start and length, so file block `i` maps to `start + i`. It supports direct lookup and sequential I/O. Growth needs adjacent space or a different run if the next block is occupied.
- `Linked allocation` follows a chain from a head block. A free block can be linked at the end. Links may live in a separate table or inside data blocks, where they reduce payload. A doubly linked design adds previous pointers for backward traversal. A damaged link can make later blocks unreachable.
- `Indexed allocation` looks up file block `i` in entry `i` of an index. It avoids traversing earlier data blocks. The index uses storage and needs capacity for new entries. Scattered blocks can add seek time on an HDD.
- `External fragmentation` divides free space into runs that may be too small for a contiguous request. `Internal fragmentation` leaves unused space inside an allocated unit. `First-fit` chooses the first adequate run in scan order. `Best-fit` chooses the smallest adequate run. The effect on later requests depends on the workload.
- A `free-space bitmap` uses one bit per allocation unit, with `1 = used` and `0 = free` in this lecture's model. A `free list` links free blocks. The worked policy allocates from the head and appends a released block to the tail.

### 5. Inodes and the NTFS MFT

- In the Unix-style model, a directory entry maps a name to an `inode` number. The inode stores metadata such as owner, permissions, size, and the block map. A direct pointer reaches a data block. Single, double, and triple indirect pointers use one, two, or three pointer-block levels.
- The lecture model uses ten direct slots and 512 addresses per pointer block. Its pointer boundaries are `F10`, `F522`, and `F262666`. Legacy ext2 and ext3 typically use twelve direct slots. Ext4 can map consecutive runs with `extents` and index multiple runs in a tree.
- In NTFS, directory lookup returns a file reference to a base record in the `Master File Table (MFT)`. The example uses 1 KiB records with typed attributes such as `$STANDARD_INFORMATION`, `$FILE_NAME`, and `$DATA`. Additional records can hold attributes that need more space.
- NTFS reserves records 0–15. Examples include record 0 `$MFT`, 1 `$MFTMirr` for the initial mirrored records, 2 `$LogFile` for transactions, 3 `$Volume` for volume properties, 4 `$AttrDef` for attribute definitions, 5 for the root directory, 6 `$Bitmap` for volume-cluster allocation, and 8 `$BadClus` for known bad clusters. The MFT's own bitmap tracks record slots.
- `Resident` data fits inside an MFT record's attribute. For `nonresident` data, the attribute maps the stream to clusters. A `VCN` is a cluster number within a stream, and an `LCN` is a cluster number on the volume. Keep the offset within the cluster when translating between them.

## Class Example

### Size and find a reading

- The lab file has 130 records of 64 bytes, so its logical size is `8,320 B`. It needs three `4,096 B` allocation units, or `12,288 B` of space. Its third unit holds `128 B` of data and `3,968 B` of slack. In the separate 100 B example at byte 4,000, `96 B` fit in F0 and `4 B` continue into F1.
- The index maps `S17` to record `65`. Its zero-based offset is `65 × 64 = 4,160 B`, which is `64 B` into `F1`. Seek to byte 4,160 and read 64 bytes. A sequential scan from the beginning visits records 0 through 65.
- Appending one more 64 B record grows the file from `8,320 B` to `8,384 B`. The new size still fits in three allocation units in this model.

### Resolve paths, links, and permissions

- From `/lab/review`, `../week05/readings.dat` resolves to `/lab/week05/readings.dat`. Following `current` from `review` reaches `week05`. A `back` symlink from `week05` to `review` creates a cycle if both links are followed.
- `readings.dat` and `readings-copy.dat` identify inode 42. `latest.dat` stores the target text `readings.dat`. After unlinking `readings.dat`, `readings-copy.dat` still opens inode 42 and `latest.dat` is dangling.
- With mode `rw- r-- ---` and no additional ACL, owner Maya can read and write, members of `lab-team` can read, and other users have no listed access.

### Map blocks and update free space

- In the contiguous layout `F0–F2` occupy blocks `10–12`, so `F1` lands at `11`. In the linked layout `10 → 17 → 23`, follow one link to find `F1` at `17`. In the indexed layout, slot 1 of index block 31 maps `F1` to `17`.
- With free runs `10–14`, `20–22`, and `30–33` in that scan order, first-fit takes `10–12` for a three-block request. Best-fit takes `20–22`, the smallest adequate run.
- The free-space bitmap starts at `10110101` with list `1 → 4 → 6`. Allocating block 1 changes the bitmap to `11110101` and leaves `4 → 6`. Releasing block 3 gives `11100101` and list `4 → 6 → 3`.

### Compare inode and MFT retrieval

- In the inode example, `4,096 ÷ 8 = 512` pointers fit in one index block. Single indirect covers `F10` through `F521`. Double indirect begins at `F522 = F(10 + 512)`. Triple indirect begins at `F262666 = F(10 + 512 + 512²)`. The lab file uses direct slots, including slot 1 to reach volume block 17 for record 65.
- In the separate NTFS example, the five bytes of `HELLO` are a resident value in record 40. The nonresident `readings.dat` stream in record 72 maps `VCN 0, 1, 2` to `LCN 10, 17, 23`. Record 129 begins at `129 × 64 = 8,256 B`, which is `64 B` into `VCN 2`. Use that same offset in `LCN 23`.

## Common Mistakes

### Separate names, objects, and access

- Infer a file's format from its actual structure. Renaming or changing the extension changes the name, while appending changes the logical data. When a link breaks, check whether it followed an object identity or a stored pathname.
- Resolve a relative pathname from the actual working directory. Use the search order for a bare shell command and the supplied path for an explicit pathname. Assess the requested permission after identifying the user.

### Separate records from allocation

- Use the correct record numbering convention, record length, and header size before seeking. A record index maps a key to a file position. The allocation map takes that position to storage.
- Count contiguous runs for contiguous allocation and count usable allocation units for a linked or indexed layout. Extra unused bytes inside the last assigned block are internal fragmentation. Read the bitmap convention before marking a block free or used.

### Check recovery and metadata scope

- For crash recovery, check for a valid commit and identify which updates the mode logs. Replay can finish the covered updates. A separate backup is needed when recovery requires a preserved copy of older file content.
- Use the stated inode format before choosing a pointer level. In NTFS, distinguish the MFT record-slot bitmap, the volume cluster file `$Bitmap`, and the bad-cluster file `$BadClus`. For resident `$DATA`, read the value inside the file record. For nonresident `$DATA`, follow the cluster map.
