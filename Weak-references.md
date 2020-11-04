## Overview
As Swift uses ARC to clear unreachable objects, reference cycles are problematic. To solve this, it is possible to declare weak references. A weak reference must always be of an optional type as ARC will set it to nil on cleanup.

