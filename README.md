# MFlix Java — MongoDB Java Driver Learning Project

![Java](https://img.shields.io/badge/Java-11-orange?logo=java) ![MongoDB](https://img.shields.io/badge/Driver-MongoDB%20Java%20Driver-green?logo=mongodb) ![Maven](https://img.shields.io/badge/Build-Maven-blue?logo=apachemaven)

A hands-on **MongoDB Java Driver** learning project based on the MFlix dataset — a sample movie database. Covers fundamental and advanced MongoDB operations using the native Java driver (not Spring Data), including CRUD, aggregation pipelines, change streams, and custom POJO codecs.

---

## What This Project Covers

| Topic | Class | Description |
|---|---|---|
| Connection setup | `MongoClientLesson` | Connecting to MongoDB, client configuration |
| Basic reads | `BasicReads`, `QueryBuilders` | `find()`, filters, projections, sorting |
| Basic writes | `BasicWrites` | `insertOne`, `updateOne`, `deleteOne` |
| Update operators | `UpdateOperators` | `$set`, `$inc`, `$push`, `$pull` |
| Aggregation | `CursorMethodsAndAggEquivalents` | Aggregation pipelines vs cursor methods |
| POJO mapping | `UsingPojoLesson`, `ActorBasic` | Mapping documents to Java objects |
| Custom codecs | `ActorCodec`, `StringObjectIdCodec` | Custom serialization/deserialization |
| Change streams | `ChangeStreams`, `ChangeStreamsInsertAndUpdate` | Real-time change event listeners |
| Error handling | `ErrorHandling` | Handling `MongoException`, write concerns |

---

## Tech Stack

| Technology | Purpose |
|---|---|
| Java 11 | Core language |
| MongoDB Java Driver | Native driver (non-Spring) |
| MFlix Dataset | Sample movie/actor/theater data |
| Maven | Build & dependency management |

---

## Dataset

Uses the **MFlix sample dataset** — available from [MongoDB Atlas Sample Data](https://www.mongodb.com/docs/atlas/sample-data/). Contains:
- `movies` — title, year, cast, genres, IMDB ratings
- `users` — name, email, password
- `theaters` — location coordinates

---

## Project Structure

```
src/main/java/
├── lessons/
│   ├── AbstractLesson.java                        # Base class with shared MongoClient setup
│   ├── MongoClientLesson.java                     # Connection bootstrapping
│   ├── BasicReads.java                            # find() queries with filters
│   ├── BasicWrites.java                           # insert, update, delete
│   ├── UpdateOperators.java                       # $set, $inc, $push etc.
│   ├── QueryBuilders.java                         # Filters.* and Sorts.*
│   ├── CursorMethodsAndAggEquivalents.java        # Aggregation pipelines
│   ├── UsingPojoLesson.java                       # POJO codec registry
│   ├── ChangeStreams.java                         # Watch for DB changes
│   ├── ChangeStreamsInsertAndUpdate.java
│   └── ErrorHandling.java
└── pojos/
    ├── ActorBasic.java                            # Basic POJO document model
    ├── ActorWithStringId.java
    ├── ActorCodec.java                            # Custom codec implementation
    └── StringObjectIdCodec.java
```

---

## How to Run

### Prerequisites
- Java 11+
- Maven 3.6+
- MongoDB Atlas account OR local MongoDB instance with MFlix data loaded

### Configuration
Update the MongoDB URI in `AbstractLesson.java`:
```java
String mongoUri = "mongodb+srv://<user>:<password>@cluster.mongodb.net/sample_mflix";
```

### Steps
```bash
git clone <repo-url>
cd mflix-java
mvn compile
mvn exec:java -Dexec.mainClass="lessons.BasicReads"
```

---

## Learning Outcomes

- Deep understanding of the MongoDB Java Driver vs Spring Data MongoDB abstraction
- How to build aggregation pipelines programmatically in Java
- Implementing custom POJO codecs for non-standard types
- Real-time data monitoring with change streams
