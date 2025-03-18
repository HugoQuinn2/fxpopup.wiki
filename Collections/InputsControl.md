# Inputs controls collection

| FieldType       | Description                                                                 | Checks                                                                        |
|-----------------|-----------------------------------------------------------------------------|-------------------------------------------------------------------------------|
| **TEXT**        | Standard text field that allows free-form text input.                       | No checks are implemented on data entry.                                      |
| **PASSWORD**    | Password field that masks the input characters.                             | No checks are implemented on data entry.                                      |
| **EMAIL**       | Text field designed for email input.                                        | The data entry must contain the structure of an email.                        |
| **PHONE**       | Text field for phone numbers, with a ComboBox for country codes.            | The data entry must contain the structure of an phone.                        |
| **NUMBER**      | Numeric field that accepts integers, doubles, or longs.                     | Input is validated to ensure it is a valid number (integer, double, or long). |
| **IP**          | Text field designed for IP address input.                                   | The data entry must contain the structure of an ip.                           |
| **MAC**         | Text field designed for MAC address input.                                  | The data entry must contain the structure of an mac.                          |
| **URL**         | Text field designed for URL input.                                          | The data entry must contain the structure of an url.                          |
| **GPS**         | Text field designed for GPS coordinates input.                              | The data entry must contain the structure of an GPS.                          |
| **BYTE**        | Text field designed for byte value input.                                   | The data entry must contain the structure of an Byte.                         |
| **HEX**         | Text field designed for hexadecimal value input.                            | The data entry must contain the structure of an hex.                          |
| **COUNTRY**     | ComboBox that allows selecting a country from a predefined list.            | No checks are implemented on data entry.                                      |
| **CHECK**       | Checkbox that toggles between `true` and `false` values.                    | Input is validated to ensure it is a boolean value (`true` or `false`).       |
| **CARD**        | Text field designed for credit card number input.                           | Input is validated to match a known card type (Visa, MasterCard, Amex).       |


