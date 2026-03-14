
## TS_lib documentation

#### `TS_lib(const Stream* s1)`

TS_lib constructor.

| Parameter | Description |
| :-------- | :------- | 
| `Stream* s1` | Stream pointer where TS_lib read/write bytes to communicate with TunerStudio. |

<hr>

#### `TS_lib(const Stream* s1, const Rt_values* rt_values, const Page* pages, const uint16_t num_pages)`

TS_lib constructor.

| Parameter | Description |
| :-------- | :------- | 
| `Stream* s1` | Pointer where TS_lib read/write bytes to communicate with TunerStudio. |
| `Rt_values* rt_values` | Struct that contains realtime data values and realtime data length. |
| `Page* pages` | Array of Page. |
| `uint16_t num_pages` | Number of elements of pages. |

<hr>

#### `void init(void)`

Initialize all internal parameters. <br>
Advice: call it in setup function. 

| Parameter | Description |
| :-------- | :------- | 
| | |

| Return | Description |
| :-------- | :------- | 
| | |

<hr>

#### `void update(void)`

Call this function frequently to update stream communication.

| Parameter | Description |
| :-------- | :------- | 
| | |

| Return | Description |
| :-------- | :------- | 
| | |

<hr>

#### `void setCodeVersion(const char* code_version)`

Change code version.

| Parameter | Description |
| :-------- | :------- | 
| `char* code_version` | New code version. |

| Return | Description |
| :-------- | :------- | 
| | |

<hr>

#### `char* getCodeVersion(void)`

Return code version.

| Parameter | Description |
| :-------- | :------- | 
| | |

| Return | Description |
| :-------- | :------- | 
| `char*` | Code version |

<hr>

#### `void setPages(const Page* pages, const uint16_t num_pages)`

Change the array of pages.

| Parameter | Description |
| :-------- | :------- | 
| `Page* pages` | Array of pages. |
| `uint16_t num_pages` | Number of Page in pages. |

| Return | Description |
| :-------- | :------- | 
| | |

<hr>

#### `Page* getPages(void)`

Return the address of the first element of pages.

| Parameter | Description |
| :-------- | :------- | 
| |  |

| Return | Description |
| :-------- | :------- | 
| `Page*` | Address of the first element of pages. |

<hr>

#### `Page* getPage(const uint16_t pageNum)`

Return the address of the 'pageNum' element of pages. If pageNum is invalid, return `nullptr`.

| Parameter | Description |
| :-------- | :------- | 
| `uint16_t pageNum` | Index of pages. |

| Return | Description |
| :-------- | :------- | 
| `Page*` | Address of the 'pageNum' element of pages, `nullptr` if pageNum is invalid. |

<hr>

#### `uint16_t getPageNum(void)`

Return number of pages.

| Parameter | Description |
| :-------- | :------- | 
| | |

| Return | Description |
| :-------- | :------- | 
| `uint16_t` | Number of pages |

<hr>

#### `void setRtData(const Rt_values* rt_values)`

Change the struct that contains realtime data values.

| Parameter | Description |
| :-------- | :------- | 
| `Rt_values* rt_values` | Realtime data struct. |

| Return | Description |
| :-------- | :------- | 
| | |

<hr>

#### `Rt_values* getRtData(void)`

Return a pointer to the realtime data struct.

| Parameter | Description |
| :-------- | :------- | 
| | |

| Return | Description |
| :-------- | :------- | 
| `Rt_values*` | Realtime data struct |