# Add a Member to a Role

Type: Corrade progressive command

Command: addtorole

Description	The addtorole command adds a member to a specified role (by name or UUID).

Permissions	grooming

Parameters	group, password, role, firstname, lastname (or agent by UUID)

The addtorole command adds a member to a specified role (by name or UUID).

| Command | Required Parameters | Required Corrade Permissions | Required Group Abilities |
| --- | --- | --- | --- |
| addtorole | group, password, role, firstname, lastname (or agent by UUID) | group | Roles→Assign Members to Any Role |

# Example
```
llInstantMessage(CORRADE,
    wasKeyValueEncode(
        [
            "command", "addtorole",
            "group", wasURLEscape(GROUP),
            "password", wasURLEscape(PASSWORD),
            "role", "Yappers", // or UUID
            // or "agent", "69ce412b-dffc-436d-86ff-d788bfa66d9d"
            "firstname", "Corrade",
            "lastname", "Resident"
        ]
    )
);
```

Optional Parameter	Possible Value	Description
target	A group name or UUID.	The group to act upon. If this parameter is omitted, then the command acts upon the configured group passed to the group parameter.


***
## Last Changes

| Version | Date | Change
| --- | --- | --- |
| Release 9.78 | 21 May 2016 | added optional parameter target |
| Release 7.34 | 21 December 2014 | added group Corrade permission |