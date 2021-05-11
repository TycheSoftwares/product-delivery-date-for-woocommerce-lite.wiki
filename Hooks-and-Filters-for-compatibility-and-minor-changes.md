## For adding custom holidays.

```
add_filter( 'prdd_lite_additional_holidays', 'prdd_lite_additional_holidays_callback', 10, 1 );
/**
 * @param string $holidays - It has the existing holidays string or an empty string.
 */
function prdd_lite_additional_holidays_callback( $holidays ) {
	if ( ! empty( $holidays ) ) {
		$holidays = $holidays . ",14-5-2021,15-5-2021";
	} else {
		$holidays = "14-5-2021,15-5-2021";
	}
	return $holidays;
}
```