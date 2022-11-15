## Query
|     | Label           | Value |
| --- | --------------- | ----- |
| 0   | cmd_getAllQueue | 0x04  |
| 1   | num_bytes[1]    | 0x00  |
| 2   | num_bytes[0]    | 0x01  |
| 3   | checkSum        | --    |

## Reply
|     | Label              | Value |
| --- | ------------------ | ----- |
| 0   | cmd_getAllQueue    | 0x04  |
| 1   | num_bytes[1]       | 0x00  |
| 2   | num_bytes[0]       | 0x24  |
| 3   | status             | --    |
| 4   | uart_id            | 0x02  |
| 5   | num_bytes_uart2[1] | 0x00  |
| 6   | num_bytes_uart2[0] | 0x0d  |
| 7   | start_time[3]      | --    |
| 8   | start_time[2]      | --    |
| 9   | start_time[1]      | --    |
| 10  | start_time[0]      | --    |
| 11  | end_time[3]        | --    |
| 12  | end_time[2]        | --    |
| 13  | end_time[1]        | --    |
| 14  | end_time[0]        | --    |
| 15  | data_uart2         | 'H'   |
| 16  | data_uart2         | 'e'   |
| 17  | data_uart2         | 'l'   |
| 18  | data_uart2         | 'l'   |
| 19  | data_uart2         | 'o'   |
| 20  | uart_id            | 0x03  |
| 21  | num_bytes_uart3[1] | 0x00  |
| 22  | num_bytes_uart3[0] | 0x0f  |
| 23  | start_time[3]      | --    |
| 24  | start_time[2]      | --    |
| 25  | start_time[1]      | --    |
| 26  | start_time[0]      | --    |
| 27  | end_time[3]        | --    |
| 28  | end_time[2]        | --    |
| 29  | end_time[1]        | --    |
| 30  | end_time[0]        | --    |
| 31  | data_uart3         | ' '   |
| 32  | data_uart3         | 'W'   |
| 33  | data_uart3         | 'o'   |
| 34  | data_uart3         | 'r'   |
| 35  | data_uart3         | 'l'   |
| 36  | data_uart3         | 'd'   |
| 37  | data_uart3         | '!'   |
| 38  | checkSum           | --    |
