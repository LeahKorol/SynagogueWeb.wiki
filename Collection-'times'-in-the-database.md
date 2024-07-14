## Prayer Structure

Each prayer is defined by the following attributes:

- **Base:** A string indicating the type of base time for the prayer.
  - If `base` is "constant", the prayer time is fixed at a specific hour.
    - **Hour:** The fixed hour of the prayer.
  - Otherwise, the prayer time is calculated based on:
    - **Delta:** The time difference in hours from the base time.

This structure allows flexibility in defining prayer times either as fixed hours or relative to a base time.



