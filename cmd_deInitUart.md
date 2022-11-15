## Query
|     | Label          | Value |
| --- | -------------- | ----- |
| 0   | cmd_deInitUart | 0x03  |
| 1   | num_bytes[1]   | 0x00  |
| 2   | num_bytes[0]   | 0x01  |
| 3   | checkSum       | --    |

## Reply
|     | Label          | Value |
| --- | -------------- | ----- |
| 0   | cmd_deInitUart | 0x03  |
| 1   | num_bytes[1]   | 0x00  |
| 2   | num_bytes[0]   | 0x02  |
| 3   | status         | --    |
| 4   | checkSum       | --    |