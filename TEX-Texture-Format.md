## TEX

Texture file format

## Header Structure

```c
Xentax:
4 bytes (uint32) - version // 7
16 bytes - hash value
4 bytes - nulls
4 bytes (uint32) - format // 3 - A8R8G8B8
  	 // 4 - R5G6B5
  	 // 5 - A4R4G4B4
 	  // 0x17 - DXT3
  	 // 0x2B - DXT1
 	 // 0x18 - A8R8G8B8 cubemap
 	 // 0x2E - A16B16G16R16F
 	 // 0x2F - A8L8
 	 // 0x32 - DXT5
  	 // 0x37 - L8
4 bytes (uint32) - image width
4 bytes (uint32) - image height
4 bytes - nulls
4 bytes (uint32) - number of mipmaps
4 bytes - nulls
4 bytes - CRC value?
```