## User
| Responsibilities | Collaborators |
|---|---|
| Know name, email, phone and profile picture | Image |
| Know the device ID used to identify the user | Database |
| Know the user's roles (entrant, owner, admin); an admin can also act as an entrant or owner | |
| Know if notifications are turned on | |
| Update or delete the profile | |

## Campsite
| Responsibilities | Collaborators |
|---|---|
| Know name, location, description (amenities), max occupancy, price and tags | User |
| Know its owner | Image |
| Know rules and cancellation policy | Reservation |
| Know available and booked dates | Rating |
| Know map location | QRCode |
| Know promo image | Database |
| Know average rating | |
| Let the owner update the details | |

## CampsiteSearch
| Responsibilities | Collaborators |
|---|---|
| Search campsites by keyword | Campsite |
| Filter by location, dates and number of guests | Database |
| Return the list of matching campsites with summary info | |

## Lottery
| Responsibilities | Collaborators |
|---|---|
| Know which campsites are in the lottery | Campsite |
| Know registration period and booking period | WaitingList |
| Know number of winners | Notification |
| Know if registration is open | Reservation |
| Draw winners when registration ends | |
| Give winners the campsites and dates still available | |
| Know if each winner reserved or declined | |
| Offer a declined spot to the next entrant on the waiting list | |
| Let the owner update it | |

## WaitingList
| Responsibilities | Collaborators |
|---|---|
| Add and remove entrants | Lottery |
| Know the optional capacity | User |
| Give the owner the list of entrants | |

## Reservation
| Responsibilities | Collaborators |
|---|---|
| Know entrant, campsite, dates and guests | User |
| Know status (active, past, cancelled, rejected) | Campsite |
| Know that the entrant accepted the rules | Notification |
| Be cancelled by the entrant or rejected by the owner | |
| Export details as a CSV file | |

## Notification
| Responsibilities | Collaborators |
|---|---|
| Know sender, receiver and message | User |
| Send lottery results, reservation updates and owner messages | Lottery |
| Send owner notifications to everyone on a waiting list | WaitingList |
| Skip users who turned notifications off | Reservation |
| Keep a log for owners and admins | Database |

## Message
| Responsibilities | Collaborators |
|---|---|
| Know sender, receiver and text | User |
| Belong to one reservation | Reservation |
| Keep message history for admin review | Database |

## Rating
| Responsibilities | Collaborators |
|---|---|
| Know entrant, campsite and stars (1 to 5) | User |
| Update the campsite's average rating | Campsite |

## Image
| Responsibilities | Collaborators |
|---|---|
| Know the image file and who uploaded it | User |
| Belong to a campsite (promo) or a user (profile) | Campsite |
| Be removed by an admin | Database |

## QRCode
| Responsibilities | Collaborators |
|---|---|
| Generate a unique code for a campsite | Campsite |
| Scan a code and open the campsite details | |

## Database
| Responsibilities | Collaborators |
|---|---|
| Save and load users, campsites, lotteries, reservations, notifications, messages and images | All other classes |
| Update data in real time | |
| Give an owner the list of their campsites | |
| Give entrants and owners their reservations by status (active, past, cancelled) | |
| Provide the app policy and guidelines | |
| Give admins lists of all campsites, profiles and images | |
| Delete campsites, profiles and images when an admin removes them; removing an owner also removes their campsites | |
