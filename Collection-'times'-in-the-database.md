## Prayer Structure

Each prayer is defined by the following attributes:

- **title:** The prayer's name (string).

- **day:** The day of the prayer. It specifies the section in which the prayer appears: 'Shabbat', 'Friday', or 'weekday'.

- **base:** A string indicating the type of base time for the prayer.
 `base` may be 'constant', 'week earliest tzeit', 'tzeit', 'candle lighting', 'sunset', 'havdala'.
  - If `base` is "constant", the prayer time is fixed at a specific hour.
    - **hour:** The fixed hour of the prayer (string, format: HH:MM).
  - If `base` is not "constant", the prayer time is calculated based on:
    - **delta:** The time difference in hours from the base time (number).

- **status:** Indicates the time context in which the prayer appears.
  - If `status` is "default", the event appears in the proper section throughout the year unless deleted.
  - If `status` is "recurring", the event appears at specific times during the year.
    - **tag:** Specifies the periods or dates. It may be 'summer', 'winter', or one of the flags from the 'hebcal' library.
  - If `status` is "special", the event appears only once on specific dates. Afterward, it is deleted.
    - **displayFrom:** The start date (string, format: YYYY-MM-DD).
    - **displayTo:** The end date (string, format: YYYY-MM-DD).

- **deleted:** Optional. Indicates if the prayer is deleted (boolean, true if deleted).
  - Deleted items should have a status of 'recurring' or 'special'. To delete a prayer permanently, remove it from the database. The `deleted` attribute is for temporary deletions.

> **Note:** **If any of the fields are missing, the behavior of the web application will be unexpected.**




