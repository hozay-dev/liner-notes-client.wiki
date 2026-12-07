This is the class diagram for Liner Notes. Listener, Curator and Admin all extend User. They live in the same users collection in MongoDB and the role field says which one a user is.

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

## How things relate

One to many
- a user writes many reviews (I call them notes on the site)
- an album has many reviews
- a curator has many crates

Many to many
- users follow other users, thats the Follow collection
- users save albums to their shelf, thats the Save collection
- a crate has many albums and the same album can be in many crates, thats the items list inside each crate

## Domain objects

- Album is our own copy of an album from the iTunes Search API. It gets saved the first time somebody reviews it, saves it or puts it in a crate
- Review is a note with a 1 to 5 rating
- Crate is an ordered list of albums with a line about each one

## User models

Every user has the fields on User. Each role adds its own
- Listener has favoriteGenre
- Curator has specialty and website
- Admin has moderationNote, which only admins can see
