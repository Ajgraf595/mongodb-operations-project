# MongoDB Operations Project – Commands Used  
Author: Alexandra Graf  
Database: `sample_mflix`  
Environment: MongoDB Compass + Mongo Shell

---

## CREATE
```js
db.users.insertOne({
  name: "Alexandra Graf",
  email: "alex@example.com"
})
```

---

## READ
```js
// 1. Movies directed by Christopher Nolan
db.movies.find({ directors: "Christopher Nolan" })

// 2. Action movies sorted by year (descending)
db.movies.find({ genres: "Action" }).sort({ year: -1 })

// 3. IMDb rating > 8 (title + imdb only)
db.movies.find(
  { "imdb.rating": { $gt: 8 } },
  { title: 1, imdb: 1, _id: 0 }
)

// 4. Movies starring both Tom Hanks and Tim Allen
db.movies.find({
  cast: { $all: ["Tom Hanks", "Tim Allen"] }
})

// 5. Movies starring ONLY Tom Hanks and Tim Allen
db.movies.find({
  $expr: { $setEquals: ["$cast", ["Tom Hanks", "Tim Allen"]] }
})

// 6. Comedy movies directed by Steven Spielberg
db.movies.find({
  genres: "Comedy",
  directors: "Steven Spielberg"
})
```

---

## UPDATE
```js
// 1 & 2 done in Compass UI:
// – Add available_on: "Sflix" to The Matrix
// – Increment metacritic of The Matrix by 1

// 3. Add "Gen Z" to all movies released in 1997
db.movies.updateMany(
  { year: 1997 },
  { $addToSet: { genres: "Gen Z" } }
)

// 4. Increase IMDb rating by 1 for all movies with rating < 5
db.movies.updateMany(
  { "imdb.rating": { $lt: 5 } },
  { $inc: { "imdb.rating": 1 } }
)
```

---

## DELETE
```js
// 1. Delete a comment with a specific ID
db.comments.deleteOne({
  _id: ObjectId("5a9427648b0beebeb69579e7")
})

// 2. Delete all comments made for "The Matrix"
const matrix = db.movies.findOne({ title: "The Matrix" })
db.comments.deleteMany({ movie_id: matrix._id })

// 3. Delete all movies that do not have any genres
db.movies.deleteMany({
  $or: [
    { genres: { $exists: false } },
    { genres: { $size: 0 } }
  ]
})
```

---

## AGGREGATE
```js
// 1. Aggregate movies by release year (earliest → latest)
db.movies.aggregate([
  { $group: { _id: "$year", movieCount: { $sum: 1 } } },
  { $sort: { _id: 1 } }
])

// 2. Average IMDb rating by director (highest → lowest)
db.movies.aggregate([
  { $match: { "imdb.rating": { $type: "number" } } },
  { $unwind: "$directors" },
  {
    $group: {
      _id: "$directors",
      avgRating: { $avg: "$imdb.rating" },
      movieCount: { $sum: 1 }
    }
  },
  { $sort: { avgRating: -1 } }
])
```
