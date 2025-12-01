
## TS_lib documentation

#### `TS_lib(const Stream* s1)`

TS_lib constructor

| Parameter | Description |
| :-------- | :------- | 
| `Stream* s1` | Stream pointer where TS_lib read/write bytes to communicate with TunerStudio. |



#### `TS_lib(const Stream* s1, const Rt_values* rt_values, const Page* pages, const uint16_t num_pages)`

TS_lib constructor

| Parameter | Description |
| :-------- | :------- | 
| `Stream* s1` | Pointer where TS_lib read/write bytes to communicate with TunerStudio. |
| `Rt_values* rt_values` | Struct that contains realtime data values and realtime data length. |
| `Page* pages` | Array of Page. |
| `uint16_t num_pages` | Number of elements of pages. |



