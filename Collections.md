The database model will be applied with Firebase Firestore. The data will be stored in collections as JSON objects. The representation of these collections will be as follows:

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
