<html><body>
<!--StartFragment--><html><head></head><body><p>[[Home]] | [[Server]] | [[Client]] | [[Security]] | <strong>Types and Limits</strong></p>
<hr>
<h2>Supported Types</h2>

Type | Notes
-- | --
boolean | true / false
nil | Absent keys
int | Integers within -2147483648 to 2147483647
float | Any decimal number, 17-digit precision
string | Any string, chunked if large
table | Nested up to depth 10, up to 2000 total entries
Instance | Any Polytoria Instance
Vector2 | Transmitted via AddVector2 / GetVector2
Vector3 | Transmitted via AddVector3 / GetVector3
Color | Transmitted via AddColor / GetColor (r, g, b, a)


<hr>
<blockquote>
<p><strong>Warning:</strong> Only change these if you know what you are doing. Values set too high can cause memory issues or allow packet abuse.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html>