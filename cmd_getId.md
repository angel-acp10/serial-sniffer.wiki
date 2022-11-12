## Query
|     | Label        | Value |
| --- | ------------ | ----- |
| 0   | cmd_getId    | 0x01  |
| 1   | num_bytes[1] | 0x00  |
| 2   | num_bytes[0] | 0x01  |
| 3   | checkSum     | --    |

## Reply
|     | Label        | Value |
| --- | ------------ | ----- |
| 0   | cmd_getId    | 0x01  |
| 1   | num_bytes[1] | 0x00  |
| 2   | num_bytes[0] | 0x01  |
| 3   | status       | --    |
| 4   | id[0]        | 'S'   |
| 5   | id[1]        | 'T'   |
| 6   | id[2]        | 'M'   |
| 7   | id[3]        | '3'   |
| 8   | id[4]        | '2'   |
| 9   | id[5]        | 'F'   |
| 10  | id[6]        | '3'   |
| 11  | id[7]        | '0'   |
| 12  | id[8]        | '2'   |
| 13  | id[9]        | 'R'   |
| 14  | id[10]       | '8'   |
| 15  | id[11]       | '\0'  |
| ... | ...          | ...   |
| 28  | id[24]       | '\0'  |
| 29  | checkSum     | --    |