# Insecure Deserialization Academy Lab: The Server Believes the Object It Is Handed

PortSwigger Web Security Academy, insecure deserialization topic, solved as training (lab 34 in my own index). This is a public training lab, not client work and not a real target. No per-instance values, no secrets, no screenshots: only the patterns and the methodology.

## The point

Serialization turns a live object into bytes so it can be stored or carried across a request. Deserialization turns those bytes back into an object the application trusts and acts on. The failure appears when the bytes round-trip through the client - in a cookie, a hidden field, a stored token - and the application rebuilds the object without checking that the bytes are the ones it issued. At that point the client is no longer sending data about the object; the client is sending the object, with every property set to whatever the client chose. Two distinct failures chain together here, and keeping them separate matters. Insecure deserialization is what made the object editable. Broken access control - the missing independent check of authorization on the server - is what turned an edited property into privilege escalation. Either failure alone is a finding; together they are the escalation. The mildest version of the chain changes a value, like a privilege flag. The severe version changes what gets built - an unexpected class, a magic method that fires somewhere in the object's lifecycle - and reaches code execution. Both versions start at the same sink: unserialize first, ask questions never.

## Pattern 1: Encoding is not authentication

Lesson: Base64 and URL encoding are transport formats. They make bytes safe to carry in a cookie; they say nothing about who produced the bytes or whether they were changed on the way. A serialized object that is only encoded can be decoded by anyone, edited in plaintext, and re-encoded, and the result is indistinguishable from the original to any check the server actually performs. The JWT labs in this series had a signature standing between the attacker and the edit, and the work was defeating it. Here there was no signature at all - nothing to defeat, because nothing was protected.

Evidence: the session cookie decoded in two steps, URL decoding first, then Base64, into a complete PHP serialized object in readable form: a User object with a username property and an admin property. Every byte of the session state was visible and editable with no key, no secret, and no integrity value to recompute afterwards.

Fix: if serialized data must round-trip through the client, protect its integrity with a server-controlled signing key or a MAC and verify it before deserializing - and treat a failed verification as the end of the request. Better, keep the state on the server and hand the client an opaque identifier that means nothing by itself.

## Pattern 2: The object carried its own authorization

Lesson: a privilege decision is only as strong as the place the deciding value lives. When the admin flag travels inside an object the client stores and returns, the client holds the privilege bit. The server did not check who I was against its own records; it read the answer out of the object I sent. This is where the deserialization issue hands over to broken access control: the edited object only became an escalation because nothing on the server re-derived the authorization decision from the authenticated identity. Any field like this - a role, a group, an account tier, a price - is set by whoever controls the bytes, and in a round-trip design that is the user.

Evidence: the decoded object carried the property `admin` set to `b:0`, boolean false, next to the username `wiener`. That single value was the difference between a regular account page and an admin panel, and it sat on my side of the connection, in my cookie.

Fix: authorization state belongs on the server, looked up from the authenticated identity on every request, never taken from client-supplied attributes. A client-supplied object may carry display preferences; it must never carry the values the server will use to decide what the client is allowed to do.

## Pattern 3: The format decides which edits are free

Lesson: serialized formats are grammars, not blobs. PHP serialization prefixes every value with its type and, for strings and arrays, its length. A boolean carries no length prefix, so flipping `b:0` to `b:1` keeps the object valid exactly as it stands. Changing a string is different work: edit the characters without fixing the `s:` length and the parser reads the wrong number of bytes and the object breaks, usually silently. Knowing the grammar tells you which tampering is a one-character change and which needs the whole structure recounted - and a broken object that fails quietly can look like the application resisting the attack when it is only resisting the syntax.

Evidence: I changed the admin value from `b:0` to `b:1` in the Inspector and let Burp re-encode. No length fields needed fixing, because a boolean has none. The server accepted the edited object on the next request, and the response gained a link to the admin panel that the original session never showed.

Fix: there is no input-side fix for a grammar the attacker is allowed to speak. The control is at the sink: do not deserialize untrusted bytes at all, and where a data format is needed between client and server, use a data-only format with an explicit schema and no object reconstruction.

## Pattern 4: The sink trusts the object, not just the values

Lesson: value tampering is the floor of this vulnerability class, not the ceiling. A deserializer does not read values out of the bytes; it rebuilds the object the bytes describe, instantiating the named class. Magic methods then fire at different points of that object's lifecycle, and the timing matters: in PHP, `__wakeup()` runs during unserialization itself; where a class defines `__unserialize()`, that method is used instead of the standard property-restoration mechanism; and `__destruct()` runs later, when the object is destroyed - not during reconstruction. Where an application or its libraries contain classes whose logic at any of these points touches files, commands, or other objects, an attacker who controls the bytes chooses which of those classes gets built - that is the gadget-chain route from a cookie to code execution. This lab needed none of that, and that is exactly the point worth recording: the sink accepted my object as authoritative with no chain at all. A control that would not stop a boolean flip stops nothing further up the same path.

Evidence: the server unserialized the edited cookie and acted on the rebuilt object as its own session state. The admin panel listed the users with delete actions, and the delete request for the target user returned a redirect back to the panel. A redirect alone proves little; the lab platform marked the exercise solved, which confirms the lab's completion conditions were met - the lab's own verdict on its goal, not independent proof of each intermediate step. No second authorization check appeared anywhere in the flow I exercised.

Fix: never pass client-controlled bytes to a native deserializer. If object state genuinely has to leave the server, protect it with a server-controlled signing key or authenticated encryption (AEAD), verify integrity before any processing, and never rely on client-supplied authorization attributes. Restricting deserialization to explicitly permitted classes is a defense-in-depth measure on top of that, not a guarantee: a permitted class can still carry dangerous methods or take part in a chain.

## What I check first now

1. Decode every cookie and token that is not obviously opaque - Base64, URL encoding, hex - and look for serialized formats: PHP `O:` and `a:` prefixes, Java streams, .NET and Python pickle markers. Treat markers as a starting signal, not proof: binary formats may show no readable signature at all, so combine content inspection with application behavior and controlled tampering tests.
2. Before assuming tampering is possible, check for a signature or MAC - and then check that it is actually verified, not just present.
3. Map which fields inside the object drive authorization or business logic: admin flags, roles, user identifiers, prices, quotas.
4. Edit format-correctly: fix length prefixes on strings, keep types consistent, and re-encode in the exact order the original was encoded in.
5. Where the format allows it, test beyond values - unexpected class names and magic-method triggers - because the sink that accepts values accepts classes from the same bytes.
6. Confirm impact by behavior, not by the response to one request: new functionality appearing and observable server-side state changes.

## Closing

Nothing in this lab was hidden or protected; the application handed me its session object, took it back, and believed what it said. That is the habit this lab builds: any state that round-trips through the client is attacker-controlled input, whatever format it wears - and a serialized object is not a data format with delusions of structure, it is a set of construction instructions the server follows on arrival: if the class is available and permitted, the class named in the bytes is the class that gets built, with whatever that class does while it is built, used, and destroyed.
