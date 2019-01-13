
# IPv4 helper procedures

IPv4 helper procedures help to parse the ip addresses, along with other general helper procedures. Details are given in the table below.

| Procedure | Parameter(s) | Description |
| :---: | :---: | :--- |
|`parse_num/2`| List with strings as elements, List to store the numbers | Used to recursively iterate into a list of strings and parse them into a list of numbers.|
|`ip_to_list/2`| String (ip) , List to store the split string | Converts an ip (string) into a list split by '.' | 
|`ip_compare_upper/2`|  Upper range of ip in list form (parsed by ip_to_list/2) , the ip [ in list form (parsed by ip_to_list/2) to test. | Compares the input ip (in list form) with Upper range of ip (in list form). All of the list elements of input ip must be less than or equal to those of upper range ip list for this procedure to return true. |
|`ip_compare_lower/2`|  Lower range of ip in list form (parsed by ip_to_list/2) , the ip [ in list form (parsed by ip_to_list/2) to test. | Compares the input ip (in list form) with Lower range of ip (in list form). All of the list elements of input ip must be greater than or equal to those of upper range ip list for this procedure to return true. |
|`ip_range_compare/3`| Lower range of ip in list form (parsed by ip_to_list/2), upper range of ip in list form (parsed by ip_to_list/2), the ip [ in list form (parsed by ip_to_list/2) to test.| Compares ips given in list form, to test within the input IP lies in the range. 
|`ip_range_compare_str/3`| Lower range of ip in string form, upper range of ip in string form, the ip in string form to test.| Compares ips given in string form, to test within the input IP lies in the range. |
|`int_range_compare/3`| Lower range (number), upper range (number), test input (number) | Compares integers with an input integer to test whether it lies in the range. |
|`char_range_compare/3`| Lower range (string), Upper range (string), Input to test (string) | Compares characters with an input character to test whether it lies in the range. For example: char_range_compare('A', 'C', 'B') returns true. |
