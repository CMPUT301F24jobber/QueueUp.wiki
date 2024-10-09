### This will be the layout of our CRC Cards:
Responsibilities | Collaborators
-- | -- |
Test resp | Test collab

***

## Main UI
### StartUpActivity
Responsibilities | Collaborators
-- | -- |
Startup page of app |
Determines whether current device has a user |
Directs to profile creation (if user does not exist) |
Directs to Homepage (if user exists) | MainActivity 

### MainActivity
Responsibilities | Collaborators
-- | -- |
Display Homepage |
Shows pages that create, join, view events | Entrant, Organizer, Administrator
Shows edit profile page |
Shows notification page | Notifications

***

## Administrator Section
### AdminActivity
Responsibilities | Collaborators
-- | -- |
Allows user to browse profiles |
Allows user to browse events |

### AdminEventActivity
Responsibilities | Collaborators
-- | -- |
Display event info |
Allows user to delete events |

### AdminUsersActivity
Responsibilities | Collaborators
-- | -- |
Display users of the app |

### AdminManageUserActivity
Responsibilities | Collaborators
-- | -- |
Display user information |
Allows user to delete user |

### AdminImageActivity
Responsibilities | Collaborators
-- | -- |
Displays images uploaded to the app |
Allows user to delete image |

***

## User Section
### UserProfileActivity
Responsibilities | Collaborators
-- | -- |
Display profile picture | User
Display username |
Display name |
Display phone number |
Display email |
Allows user to edit profile |
Display notification settings | Notification

### EditUserActivity
Responsibilities | Collaborators
-- | -- |
Displays edit profile picture | EditUser
Allows user to edit name |

***
## Entrant Section
### EntrantHomeActivity
Responsibilities | Collaborators
-- | -- |
Displays events |
Allows user to check event info | ViewEventActivity

### ViewEventActivity
Responsibilities | Collaborators
-- | -- |
Displays event info | Event
Allows user to join waitlist |

***

# Classes
### User
Responsibilities | Collaborators
-- | -- |
Contains name |
Contains phone number |
Contains email |
Contains gender |
Contains age |
Recognizes device ID *** |
Add/Remove profile picture |

### Notifications
Responsibilities | Collaborators
-- | -- |
Invitations |
Spot opens up for lottery system (sort of like eClass shopping cart) |
Removed from event | Administrator
Win/Lose lottery |
Confirmation for entering event event |

### Organizer
Responsibilities | Collaborators
-- | -- |
Create events | User
Set requirements | Event
Image upload (poster) |
Generate QR Codes |
View Entrants |
Send notifications | Notification
Verify geolocation (optional) |

### Administrator
Responsibilities | Collaborators
-- | -- |
Browse events | User
Remove events | Notification
Browse profiles | Event
Remove profiles |
Browse images |
Remove images |
Remove facilities that violate app policy |
Upload images |

### Entrant
Responsibilities | Collaborators
-- | -- |
Join/Unjoin waiting list | Event
Receive/Opt out of notifications | Notification
Sign up/Decline if selected for event | User

### Event
Responsibilities | Collaborators
-- | -- |
Contains event information | Organizer
Contains event poster | Notification
Manages event QR code | 

#

# Interfaces
TBD