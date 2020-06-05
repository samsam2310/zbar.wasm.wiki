## Public functions
### scanImageData
`async (image: ImageData, scanner?: ImageScanner | undefined) => Array<Symbol>`

#### Arguments
* image: [ImageData](https://developer.mozilla.org/en-US/docs/Web/API/ImageData) object to be scanned.
* scanner: [ImageScanner](#ImageScanner) for scanning, the default scanner is used if omit.

#### Return
Array of [Symbol](#Symbol)


### scanRGBABuffer
`async (buffer: ArrayBuffer, width: number, height: number, scanner?: ImageScanner | undefined) => Array<Symbol>`

#### Arguments
* buffer: ArrayBuffer in RGBA format (32 bits for each pixel).
* width: Image width.
* height: Image height.
* scanner: [ImageScanner](#ImageScanner) for scanning, the default scanner is used if omit.

#### Return
Array of [Symbol](#Symbol)


### scanGrayBuffer
`async (buffer: ArrayBuffer, width: number, height: number, scanner?: ImageScanner | undefined) => Array<Symbol>`

#### Arguments
* buffer: ArrayBuffer in Gray(Y800) format (8 bits bits for each pixel).
* width: Image width.
* height: Image height.
* scanner: [ImageScanner](#ImageScanner) for scanning, the default scanner is used if omit.

#### Return
Array of [Symbol](#Symbol)


### getDefaultScanner
`async () => ImageScanner`

#### Return
Return the default global [ImageScanner](#ImageScanner) used by public functions.


## ImageScanner
Mapping to `ZBar::ImageScanner`, see [here](http://zbar.sourceforge.net/api/classzbar_1_1ImageScanner.html).

### create
`static async () => ImageScanner`

#### Return
New ImageScanner object.

### destroy
`() => void`

Destroy this ImageScanner and release memory.

### setConfig
`(sym: ZBarSymbolType, conf: ZBarConfigType, value: number) => number`

#### Arguments
* sym: Symbol type which configuration apply to. See [here](http://zbar.sourceforge.net/api/zbar_8h.html#f7818ad6458f9f40362eecda97acdcb0).
* conf: Configuration type to update. See [here](http://zbar.sourceforge.net/api/zbar_8h.html#f7818ad6458f9f40362eecda97acdcb0).
* value

#### Return
0 for success, non-0 for failure. See [here](http://zbar.sourceforge.net/api/zbar_8h.html#a496a83a6ee1ae12b4064a8aa8406a92)

### enableCache
`(enable?: boolean) => void`

See [here](http://zbar.sourceforge.net/api/zbar_8h.html#883219fe0b8028d216c95d2bb4cf0634).

### recycleImage
`(image: Image): void`

See [here](http://zbar.sourceforge.net/api/zbar_8h.html#4a438426f3602b9983c57424a1e8b014)

### scan
`(image: Image) => number`

#### Arguments
* image: [Image](#Image) to scan.

#### Return
\>0 if symbols were successfully decoded from the image, 0 if no symbols were found or -1 if an error occurs

### getResults
`() => Array<Symbol>`

Return scanned results. See [Symbol](#Symbol).

## Image
TODO

## Symbol
TODO