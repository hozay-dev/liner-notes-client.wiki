UML class diagram for Liner Notes. Listener, Curator and Admin are three user models that extend User (they share the users collection in MongoDB and the role field says which one it is).

```mermaid
classDiagram
  class User {
    +String _id
    +String username
    +String password
    +String firstName
    +String lastName
    +String email
    +String phone
    +String bio
    +String role
    +Date createdAt
  }
  class Listener {
    +String favoriteGenre
  }
  class Curator {
    +String specialty
    +String website
  }
  class Admin {
    +String moderationNote
  }
  class Album {
    +String _id
    +String title
    +String artist
    +String artworkUrl
    +String genre
    +Date releaseDate
    +Number trackCount
  }
  class Review {
    +String _id
    +Number rating
    +String body
    +Date createdAt
  }
  class Crate {
    +String _id
    +String title
    +String description
    +Boolean published
    +Date updatedAt
  }
  class CrateItem {
    +String note
  }
  class Save {
    +String _id
    +Date createdAt
  }
  class Follow {
    +String _id
    +Date createdAt
  }
  User <|-- Listener
  User <|-- Curator
  User <|-- Admin
  User "1" --> "*" Review : writes
  Album "1" --> "*" Review : has
  Curator "1" --> "*" Crate : curates
  Crate "1" *-- "*" CrateItem : items
  CrateItem "*" --> "1" Album
  User "1" --> "*" Save
  Save "*" --> "1" Album
  User "1" --> "*" Follow : follower
  Follow "*" --> "1" User : followed
```

## Relationships

One to many
- a User writes many Reviews
- an Album has many Reviews
- a Curator has many Crates

Many to many
- User to User through Follow (who follows who)
- User to Album through Save (the shelf)
- Crate to Album through the crate items (an album can be in many crates, a crate has many albums)

## Domain objects
- Album: our copy of an album from the iTunes Search API
- Review: a note and a 1 to 5 rating
- Crate: an ordered list of albums with a line about each one

## User models
- Listener: favoriteGenre
- Curator: specialty, website
- Admin: moderationNote
