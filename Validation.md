The purpose of our validation scheme is to produce a single portable validation system that can generate documentation for all platforms when compiled on each of the individual platforms.

There are four steps to validation, as described below.

# Schema Validation

  Schema validation is concerned with two aspects of configuration: is the supplied option valid, and is the supplied value acceptable?

    Schema s;
    s.initialize();
    s.addOption("app.buffer.size",       /* Option name */
                Option::Numeric,         /* Option type */
                "The number of bytes used for buffering data",  /* Description */
                ValidRange(1024, 4096),       /* Validation Object */
                AnyPlatform(),                   /* Platform validator */
                NoConsistencyChecks(),           /* Consistency validator */
                NumericDefault(2048);                    /* Default */

In this example, there is one valid range, between 1024 and 4096.  The SchemaValidatorInterface is implemented by several other classes, including the following:

* AnyOf
* AllOf
* NoneOf
* ValidDiscrete
* InvalidRange

These validators can be composed, and the resulting conditions will be checked any time an option is set.  Documentation reflecting the limitations will also be generated.

Here's an example of a more complex validator:
    AnyOf(ValidRange(1024,2048), ValidDiscreteNumeric(8192), ValidDiscreteNumeric(65536))

# Platform Validation

Any platform-specific restrictions can be added with a PlatformValidator.  A PlatformValidator is essentially a dictionary of SchemaValidators indexed by PlatformID.  If the global SchemaValidator succeeds, we next check if there is a PlatformValidator for the platform we're currently running on.  If there is, we check that validator.  If it fails, we can inform the user that the option they're trying to set isn't available on the current platform, even though it is part of a valid configuration.

    Schema s;
    s.initialize();
    s.addOption("app.buffer.size",       /* Option name */
                Option::Numeric,         /* Option type */
                "The number of bytes used for buffering data",  /* Description */
                ValidRange(1024, 4096),       /* Validation Object */
                PlatformRestriction(Platform::Linux, InvalidRange(1024,2048)),
                NoConsistencyChecks(),           /* Consistency validator */
                NumericDefault(2048);                    /* Default */

PlatformRestrictions are composable using the AllOf object:

  AllOf(PlatformRestriction(Platform::Linux, InvalidRange(1024,2048)), PlatformRestriction(Platform::Windows, InvalidRange(2048,4096)))

# Consistency Validation

Consistency validation is the most complex of the validators, because it deals with the relationship of options to one another.  Because of this, we can't check consistency whenever an option is set.  We need the user to tell us that their configuration is complete.  To do this, they call the Configuration::apply() method.  This runs the consistency validation, and if everything passes, proceeds to the instantiation checks.

    Schema s;
    s.initialize();
    s.addOption("app.buffer.size",       /* Option name */
                Option::Numeric,         /* Option type */
                "The number of bytes used for buffering data",  /* Description */
                ValidRange(1024, 4096),       /* Validation Object */
                AnyPlatform(),                   /* Platform validator */
                ConsistencyCheck(GreaterThan(ValueOf("x.y.z")),           /* Consistency validator */
                NumericDefault(2048);                    /* Default */

Simple consistency checks can be done this way.  For more complex relationships, the user may need to implement a custom ConsistencyValidator.

# Instantiation Validation

Instantiation validation is the most difficult, because it is only at this point that we begin to change the state of the system as a result of applying the configuration.  In order to correctly do instantiation validation, the object being configured must be able to apply an option, and then _back it out_ if any error occurs.  If the object is unable to back out an option, there is no way to validate, we can only report an error and proceed.