The database model will be applied with Firebase Firestore. The data will be stored in collections as JSON objects. The representation of these collections will be as follows:

## All collections

about: {
   riendsList: string,
   rules: string
}

congrats: {
    content: string
}

contact: {
    address: string,
    email: string,
    id: string,
    phone: string,
}

contributes: {
    accountHolderName: string,
    accountNumber: string,
    bankNumber: string,
    branchNumber: string,
    phoneNumber: string
}

eventGallery: {
    name: string,
    url: string
}

events: {
    date: string,
    description: string,
    endTime: string,
    hebrewDate: string,
    idevent: string,
    isAllDay: boolean,
    location: string,
    rangeDescription: string,
    startTime: string
}

hallDetails: {
    name: string,
    phone: string
}

lessonsActivities: {
    endTime: string,
    location: string,
    showEndTime: boolean,
    time: string,
    title: string
}

times: {
   base: string,
   day: string,
   delta: string,
   status: string,
   tag: string,
   title: string
}

weekdayTimes: {
   always: boolean,
   endDate: string,
   startDate: string,
   time: string,
   title: string
}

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

- **cancelled:** Optional. Indicates if the prayer is cancelled (boolean, true if cancelled).
  - Cancelled items should have a status of 'recurring' or 'special'. To delete a prayer permanently, remove it from the database. The `cancelled` attribute is for temporary deletions.

**How to Cancel a Prayer?**
1. The admin clicks 'cancel for specific dates'.
2. The admin chooses a range of dates when the default/recurring prayer won't appear.
3. A new prayer with status 'special' is added to the database. The dates the admin chose are the displayFrom and displayTo fields.
4. The default/recurring prayer still appears in the database. The web application is designed to not present it on the specific dates that were chosen.

The default/recurring prayer remains in the database to ensure it can be presented outside the specified cancellation dates. The only difference is a special prayer with cancelled: true will be added to handle the temporary removal for the specified dates.

> **Note:** **If any of the fields are missing, the behavior of the web application will be unexpected.**
