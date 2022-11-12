## Query
|     | Label         | Value |
| --- | ------------- | ----- |
| 0   | cmd_setConfig | 0x02  |
| 1   | num_bytes[1]  | 0x00  |
| 2   | num_bytes[0]  | 0x07  |
| 3   | mode          | --    |
| 4   | baudrate[2]   | --    |
| 5   | baudrate[1]   | --    |
| 6   | baudrate[0]   | --    |
| 7   | basic         | --    |
| 8   | clock         | --    |
| 9   | checkSum      | --    |

## Reply
|     | Label         | Value |
| --- | ------------- | ----- |
| 0   | cmd_setConfig | 0x02  |
| 1   | num_bytes[1]  | 0x00  |
| 2   | num_bytes[0]  | 0x02  |
| 3   | status        | --    |
| 4   | checkSum      | --    |