<html><body>
<!--StartFragment--><html><head></head><body><p>[[Home]] | [[Server]] | [[Client]] | <strong>Security</strong> | [[Types and Limits]]</p>
<hr>
<h3><code>Security.TypeOf(Value, ExpectedType?)</code></h3>
<p>When called with <strong>one argument</strong>, returns the type of the value as a string.
When called with <strong>two arguments</strong>, returns <code>true</code> or <code>false</code> depending on whether the value matches the expected type.</p>

Parameter | Type | Description
-- | -- | --
Value | any | The value to check.
ExpectedType (optional) | string | The type to validate against. Case-insensitive.


<blockquote>
<p>Passing <code>"number"</code> as the expected type matches <strong>both</strong> <code>int</code> and <code>float</code>.</p>
</blockquote>
<p><strong>Possible return values when used without ExpectedType:</strong></p>
<p><code>"nil"</code> <code>"bool"</code> <code>"int"</code> <code>"float"</code> <code>"string"</code> <code>"table"</code> <code>"Instance"</code> <code>"Vector2"</code> <code>"Vector3"</code> <code>"Color"</code> <code>"unknown"</code></p>
<hr>
<pre><code class="language-lua">local Security = NetworkModule.Security

-- Returns type as a string
Security.TypeOf(42)                       -- "int"
Security.TypeOf(3.14)                     -- "float"
Security.TypeOf("hello")                  -- "string"
Security.TypeOf(Vector3.New())            -- "Vector3"
Security.TypeOf(Color.New())              -- "Color"

-- Validates against an expected type
Security.TypeOf(42, "int")                -- true
Security.TypeOf(42, "INT")                -- true  (case-insensitive)
Security.TypeOf(42, "number")             -- true  (matches int and float)
Security.TypeOf(42, "float")              -- false
Security.TypeOf(nil, "string")            -- false
Security.TypeOf(Vector3.New(), "Vector3") -- true
</code></pre>
<hr>
<h2>Recommended Usage</h2>
<p><strong>Always validate incoming data</strong> at the top of <code>OnServerEvent</code> before trusting it.</p>
<pre><code class="language-lua">Event.OnServerEvent = function(Player, ID, Name, Position)
    if not Security.TypeOf(ID, "int")
    or not Security.TypeOf(Name, "string")
    or not Security.TypeOf(Position, "Vector3") then
        warn("Player " .. Player.UserID .. " sent invalid data")
        return
    end
    -- safe to use from here
end
</code></pre></body></html><!--EndFragment-->
</body>
</html>