# Log Format

## [RFC 3164](https://tools.ietf.org/html/rfc3164)

## [Common Event Format (CEF) Version 25](https://community.microfocus.com/t5/ArcSight-Connectors/ArcSight-Common-Event-Format-CEF-Implementation-Standard/ta-p/1645557)

CEF:Version|Device Vendor|Device Product|Device Version|Device Event Class ID|Name|Severity|[Extension]

## Header Field Defitions

### Version

Version is an integer and identifies the version of the CEF format. Event consumers use this information to determine what the following fields represent. The current CEF version is 0 (CEF:0).

### Device Vendor

Device Vendor string that when used with the Device Product, Device Version strings uniquely identify the type of sending device.

### Device Product

Device Product string that when used with the Device Vendor, Device Version strings uniquely identify the type of sending device.

### Device Version

Device Version string that when used with the Device Vendor, Device Product strings uniquely identify the type of sending device.

### Device Event Class ID

Device Event Class ID is a unique identifier per event-type. This can be a string or an integer. Device Event Class
ID identifies the type of event reported. In the intrusion detection system (IDS) world, each signature or rule
that detects certain activity has a unique Device Event Class ID assigned. This is a requirement for other types of
devices as well, and helps correlation engines process the events. Also known as Signature ID.

### Name

Name is a string representing a human-readable and understandable description of the event. The event name should not contain information that is specifically mentioned in other fields. For example: "Port scan from 10.0.0.1 targeting 20.1.1.1" is not a good event name. It should be: "Port scan". The other information is redundant and can be picked up from the other fields.

### Serverity

Severity is a string or integer and reflects the importance of the event. The valid string values are Unknown, Low,
Medium, High, and Very-High. The valid integer values are 0-3=Low, 4-6=Medium, 7- 8=High, and 9-10=Very-High.

### Extension

The Extension field contains a collection of key-value pairs. The keys are part of a predefined set. The standard
allows for including additional keys as outlined in “ArcSight Extension Directory” later in this document. An event
can contain any number of key-value pairs in any order, separated by spaces (" "). If a field contains a space,
such as a file name, this is valid and can be logged in exactly that manner, as shown below:

### Character Encoding

Because CEF uses the UTF-8 Unicode encoding method, certain symbols must use character encoding. Within this context, character encoding specifies how to represent characters that could be misinterpreted within the schema.

#### Spaces

Spaces used in the header are valid. Do not encode a space character by using \<space>.

#### Pipe (|)

If a pipe (|) is used in the header, it has to be escaped with a backslash (\\). But note that pipes in the extension do not need escaping.

#### Blackslash (\\)

If a backslash (\\) is used in the header or the extension, it has to be escaped with another backslash (\\).

#### Equal Sign (=)

If an equal sign (=) is used in the extensions, it has to be escaped with a backslash (\\). Equal signs in the
header need no escaping.

#### Multi-line

Multi-line fields can be sent by CEF by encoding the newline character as \n or \r. Note that multiple lines are
only allowed in the value part of the extensions.
