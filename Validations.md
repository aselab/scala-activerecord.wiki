## Available validations by default

Annotation | Arguments |  Description
---------|--------|--------
@Required | |Check for null or empty or white space only string.
@Length | min = 0, max = Integer.MAX_NUM|Check for string length between `min` to `max`.
@Range | min = Double.NEGATIVE_INFINITY, max = Double.POSITIVE_INFINITY|Check for numeric value between `min` to `max`.
@Accepted | |Check for value is `true`.
@Email | |Check for string is e-mail formatted.
@Unique | |Check for the unique field value in DB.
@NumberEnum | value |Check if a numeric array `value` contains field value.
@StringEnum | value |Check if a string array `value` contains field value.
@Format| value |Check if a regular expression `value` matches field value.
@Confirmation| value = "" |Check if the same value is set in the field name of `value`, and with a `_confirmation` suffix field.

- message
- on

## How to create the custom validation

TODO
