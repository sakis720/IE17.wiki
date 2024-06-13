## SMB

3D Model object format

## Header Structure

```c
4 bytes (uint32) - version // 19
4 bytes (uint32) - material version //414
4 bytes - mesh version //2
4 bytes - render packet version //9
4 bytes -  collision mesh version //6
16 bytes - hash value
4 bytes - null
4 bytes - render option
	 (ecto1_static_firehouse.smb)
   	 // 0x0 - Render Nothing
	 // 0x2 - Render mesh stretched witdh 
	 // 0x3 - Render mesh upwards streched
	 // 0x4 - Render mesh upwards stretched with texture
	 // 0x18 - Render Model
	 // and many more that I need to check
4 bytes - CMesh::loadHeader // it seems the version is devided by 2 in the files is 4/2 =2
4 bytes - null
4 bytes - CCollisionMesh::loadBinary // same 12/2 = 6 same as the files above
4 bytes - 1 //need to be one else crash // must be the render packet
2 bytes - null
```