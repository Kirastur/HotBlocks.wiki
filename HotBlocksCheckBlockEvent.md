# Overview
This Event is sent when a block should be checked if there is a fitting rule for it. Mostly this is done if a player steps on a block, but in can also triggered by the _checkBlock_ or _checpPlayer_ API-function.

The Event should return the [[ConfigRule]] object, if a matching one is found. If the Event does not deliver a ConfigRule, the Systems tries to execute a default algorithm to find a fitting rule. If the default algorithm also doesn't find a rule, the systems assumes that there is nothing to do and the block stays untouched.

You can cancel event which means the internal default algorithm is not executed and no modification is planned.

# Functions


