Posting here for future reference. ShipContainer and ShipModel must be named that, as the names are used to find the components in the main script. Everything else can be renamed, they're mostly named as they are for my convenience

- ShipName (parent class), has the rigidbody and ship scripts
  - ShipContainer, empty and used purely for rotating the ship around
    - Camera
    - ShipScale, empty and used to get the model in the right position and apply any transforms (like scaling!)
      - ShipModel, the ship's model with a mesh collider on. Must be convex unfortunately
        - Any visuals that should rotate with the ship when it flips, such as the trail.
          I currently use a trail renderer, particle system, and point light.