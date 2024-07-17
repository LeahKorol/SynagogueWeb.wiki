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

> **Note:** **If any of the fields are missing, the behavior of the web application will be unexpected.**
