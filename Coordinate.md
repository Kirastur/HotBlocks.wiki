# Overview
To make things more efficient, we don't use the standard _Location_ object to identify a block position. Instead we use the _world_ plus simple _X/Y/Z_ Integer values. The new _Coordinate_ record carries the X/Y/Z part.

# Converting a Location to Coordinates
Use one of the following static functions to convert a Vector or Location to Coordinate:

    public static Coordinate of(Vector vector)
    public static Coordinate of(Location location)

# Converting a Coordinate to a Location
Use the following function to convert a Coordinate to a Location:

    public Location toLocation(World world)

# Example
    Location location = new Location (world, 10.0, 20.0, 30.0);
    Coordinate coordinate = Coordinate.of(location);
    Location location2 = coordinate.toLocation(world);
As a result all three objects are pointing to the same block (if we ignore that a Coordinate does not carry the world information). But Coordinates are faster because we ignore the decimal places. A Block can only allign to integer. And we use _record_ instead of _object_, so we have a cheap compare.
