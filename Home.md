# JMDL File Format Specification

This document provides an overview of the `.jmdl` file format used in **Dragon Ball Fusions** for the Nintendo 3DS. It outlines the structure of the format based on reverse-engineering efforts.

**Note:** Field names have been simplified for clarity, and some fields may not be fully understood due to limited documentation.

## Table of Contents

- [File Structure Overview](#file-structure-overview)
- [jMDL Header](#jmdl-header)
- [Skeleton Subheader](#skeleton-subheader)
- [Skeleton Table Entry](#skeleton-table-entry)
- [Mesh Data Subheader](#mesh-data-subheader)
- [Mesh Data Addresses](#mesh-data-addresses)
- [Mesh Data Entry](#mesh-data-entry)
- [Vertex Buffer Descriptor](#vertex-buffer-descriptor)
- [Vertex Buffer Info](#vertex-buffer-info)
- [Face Buffer](#face-buffer)
- [Component Types](#component-types)
- [Data Types](#data-types)
- [Import Process](#import-process)
- [Notes](#notes)

## File Structure Overview

The `.jmdl` file consists of:

- **Header**
- **Bound Box**
- **Skeleton Data**
- **Mesh Data Tables**
- **Vertex Buffers**
- **Polygon Buffers**
- **Image Data (jIMG)**

Offsets are relative to each respective block unless stated otherwise.

## jMDL Header

| Relative Position (bytes) | Data Type | Size (bytes) | Variable Name | Description                         |
|---------------------------|-----------|--------------|---------------|-------------------------------------|
| 0                         | `uint32`  | 4            | `file_id`     | File identifier (`'jMDL'`)          |
| 4                         | `uint32`  | 4            | `size`        | Size of image data                  |
| 8                         | `uint32`  | 4            | `count`       | Unknown (possibly a count)          |
| 12                        | `uint32`  | 4            | `addr_table1` | Offset to Skeleton Subheader        |
| 16                        | `uint32`  | 4            | `addr_table2` | Offset to Mesh Data Subheader       |
| 20                        | `uint32`  | 4            | `addr_table3` | Offset to Additional Data           |
| 24                        | `uint32`  | 4            | `addr_table4` | Offset to Empty or Unused Block     |
| 28                        | `uint32`  | 4            | `addr_table5` | Offset to Vertex Buffer Descriptor  |
| 32                        | `uint32`  | 4            | `addr_table6` | Offset to Vertex Buffer Data        |
| 36                        | `uint32`  | 4            | `addr_table7` | Offset to Additional Buffers        |
| 40                        | `uint32`  | 4            | `addr_table8` | Offset to Image Data (`jIMG`)       |
| 44                        | `uint32`  | 4            | `addr_table9` | Offset to End of File or Padding    |

## Skeleton Subheader

| Relative Position (bytes) | Data Type | Size (bytes) | Variable Name     | Description                             |
|---------------------------|-----------|--------------|-------------------|-----------------------------------------|
| 0                         | `uint16`  | 2            | `bone_count`      | Total number of bones                   |
| 2                         | `uint16`  | 2            | `used_bone_count` | Number of bones actually used           |

## Skeleton Table Entry

Each skeleton entry is 48 bytes long.

| Relative Position (bytes) | Data Type | Size (bytes) | Variable Name   | Description                          |
|---------------------------|-----------|--------------|-----------------|--------------------------------------|
| 0                         | `uint32`  | 4            | `hash`          | Bone name hash                       |
| 4                         | `float`   | 4            | `pos_x`         | Position X                           |
| 8                         | `float`   | 4            | `pos_y`         | Position Y                           |
| 12                        | `float`   | 4            | `pos_z`         | Position Z                           |
| 16                        | `float`   | 4            | `rot_x`         | Rotation X                           |
| 20                        | `float`   | 4            | `rot_y`         | Rotation Y                           |
| 24                        | `float`   | 4            | `rot_z`         | Rotation Z                           |
| 28                        | `float`   | 4            | `scale_x`       | Scale X                              |
| 32                        | `float`   | 4            | `scale_y`       | Scale Y                              |
| 36                        | `float`   | 4            | `scale_z`       | Scale Z                              |
| 40                        | `int16`   | 2            | `parent_index`  | Parent bone index (0-based)          |
| 42                        | `uint16`  | 2            | `unknown`       | Unknown                              |

## Mesh Data Subheader

| Relative Position (bytes) | Data Type | Size (bytes) | Variable Name | Description             |
|---------------------------|-----------|--------------|---------------|-------------------------|
| 0                         | `uint32`  | 4            | `mesh_count`  | Number of mesh entries  |

## Mesh Data Addresses

For each mesh entry, there is an address pointing to its data.

| Relative Position (bytes) | Data Type | Size (bytes) | Variable Name | Description                          |
|---------------------------|-----------|--------------|---------------|--------------------------------------|
| 0                         | `uint32`  | 4            | `mesh_offset` | Offset to the mesh data (relative to start of block) |

## Mesh Data Entry

Each mesh data entry is 112 bytes long.

| Relative Position (bytes) | Data Type | Size (bytes) | Variable Name       | Description                      |
|---------------------------|-----------|--------------|---------------------|----------------------------------|
| 0                         | `uint16`  | 2            | `material_id`       | Material identifier              |
| 2                         | `uint16`  | 2            | `unknown1`          | Unknown                          |
| 4                         | `uint16`  | 2            | `vertex_start`      | Start index of vertices          |
| 6                         | `uint16`  | 2            | `vertex_count`      | Number of vertices               |
| 8                         | `uint32`  | 4            | `unknown2`          | Unknown                          |
| 12                        | `float`   | 4            | `bounding_box_min_x`| Bounding box minimum X           |
| 16                        | `float`   | 4            | `bounding_box_min_y`| Bounding box minimum Y           |
| 20                        | `float`   | 4            | `bounding_box_min_z`| Bounding box minimum Z           |
| 24                        | `float`   | 4            | `bounding_box_max_x`| Bounding box maximum X           |
| 28                        | `float`   | 4            | `bounding_box_max_y`| Bounding box maximum Y           |
| 32                        | `float`   | 4            | `bounding_box_max_z`| Bounding box maximum Z           |
| ...                       |           |              |                     | (Additional unknown fields)      |

**Note:** Only the initial fields are defined here due to the complexity and unknown nature of subsequent fields.

## Vertex Buffer Descriptor

| Relative Position (bytes) | Data Type | Size (bytes) | Variable Name | Description                                  |
|---------------------------|-----------|--------------|---------------|----------------------------------------------|
| 0                         | `uint32`  | 4            | `data_offset` | Offset to vertex data                        |
| 4                         | `uint8`   | 1            | `component`   | Component type (e.g., position, normal)      |
| 5                         | `uint8`   | 1            | `data_type`   | Data type (e.g., float, short)               |
| 6                         | `uint8`   | 1            | `count`       | Number of elements per vertex                |
| 7                         | `uint8`   | 1            | `stride`      | Stride (in bytes) between vertices           |

## Vertex Buffer Info

| Relative Position (bytes) | Data Type | Size (bytes) | Variable Name        | Description                            |
|---------------------------|-----------|--------------|----------------------|----------------------------------------|
| 0                         | `uint32`  | 4            | `buffer_offset`      | Offset to the vertex buffer            |
| 4                         | `uint32`  | 4            | `buffer_size`        | Size of the vertex buffer              |
| 8                         | `uint32`  | 4            | `descriptor_count`   | Number of descriptors                  |
| 12                        | `uint32`  | 4            | `descriptor_offset`  | Offset to vertex buffer descriptors    |
| 16                        | `uint32`  | 4            | `unknown1`           | Unknown (usually zero)                 |
| 20                        | `uint32`  | 4            | `hash`               | Hash value (possibly for identification)|

## Face Buffer

| Relative Position (bytes) | Data Type | Size (bytes) | Variable Name | Description                      |
|---------------------------|-----------|--------------|---------------|----------------------------------|
| 0                         | `uint32`  | 4            | `face_offset` | Offset to the face buffer        |
| 4                         | `uint32`  | 4            | `face_size`   | Size of the face buffer          |
| 8                         | `uint32`  | 4            | `face_count`  | Number of faces                  |
| 12                        | `uint32`  | 4            | `unknown`     | Unknown                          |

## Component Types

The `component` field in the **Vertex Buffer Descriptor** indicates the type of vertex data.

| Value | Component Type | Description       |
|-------|----------------|-------------------|
| 1     | Position       | Vertex positions  |
| 2     | Normal         | Vertex normals    |
| 5     | Bone IDs       | Bone identifiers  |
| 6     | Bone Weights   | Skin weights      |
| 7     | Vertex Color   | Vertex colors     |
| 8     | Texture UV     | Texture coordinates|

## Data Types

The `data_type` field specifies the data type of each component.

| Value | Data Type      | Description                       |
|-------|----------------|-----------------------------------|
| 0     | Float          | 32-bit floating-point             |
| 1     | Signed Short   | 16-bit signed integer             |
| 2     | Unsigned Byte  | 8-bit unsigned integer            |
| 3     | Signed Byte    | 8-bit signed integer (normalized) |

## Import Process

1. **Read Header:** Parse the jMDL header to obtain offsets to various data blocks.
2. **Parse Skeleton:** Use the Skeleton Subheader and Table Entries to reconstruct the bone hierarchy.
3. **Read Mesh Data:** Access mesh data entries using the Mesh Data Addresses.
4. **Read Vertex Buffers:**
   - Use the Vertex Buffer Info and Descriptor to read vertex data.
   - Components are read based on their type and data type.
5. **Read Face Buffers:** Use the Face Buffer to read indices for mesh faces.
6. **Construct Mesh:**
   - Build the mesh geometry using vertices and faces.
   - Apply transformations based on skeleton data.

## Notes

- **Endianness:** The data is in little-endian format.
- **Offsets:** All offsets are relative to their respective data blocks unless specified.
- **Hashes:** Hash values are used for naming and identification but may require a hash function to decode.
- **Unknown Fields:** Fields labeled as `unknown` are placeholders for data whose purpose is not yet determined.

