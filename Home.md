Configuration is a critical part of any software library, and over time, can grow unwieldy if not managed well. Developers frequently add new options, seldom remove existing options, and sometimes need to change defaults, which is a maintenance issue for users of the product. Typically, different code handles validation of the schema, validation of the applicability of the options to the current platform, validation of the viability of a particular set of configuration options, and validation of the instantiation of objects that rely on this configuration. Sometimes, these steps are skipped entirely, and error detection occurs when an object cannot be created or an exception is thrown. 

This project aims to provide a declarative way of using configuration that can address all of these validation steps, as well as generate configuration documentation.

Our approach to configuration is event-driven.  Rather than viewing a configuration as a database of values that can be accessed as necessary, developers link objects to the configuration options they expect, and the objects are notified when there is a change.  This allows for validation of options which interact with each other, which can be difficult to handle otherwise.

Here's an outline of what we still need to accomplish: [[Plans]]

[[Validation]] is the most critical part of the project at this point.  The wiki page documents how different parts of the config are validated.