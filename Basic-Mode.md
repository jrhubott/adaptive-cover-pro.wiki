## Basic mode

The pipeline skips the Climate handler (priority 50). When the sun is within the configured field of view and above the minimum elevation, the integration uses the geometrically calculated blind position to block direct sunlight. Otherwise it falls back to the default position or the configured sunset position if the sun has set.
