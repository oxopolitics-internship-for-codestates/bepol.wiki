# Database design
## Collections

### users
```js
{
	"_id": ObjectID,
	"username": String,
        "email": String,
	"gender": string,
	"age": Number,
	"code": String,
}
```

### posts
```js
{
	"_id": ObjectID,
	"createdAt": timestamp,
        "username": string,
        "userId": ObjectId,
	"title": String,
	"userId": ObjectID,
	"category": Array,
	"purport": String,
	"contents": String,
	"attachments": Array,
	"agrees": Number, 
	"disagrees": Number,
        "comments": Number,
}
```

### post_answers
```js
{
	"id": post_id + user_id,
	"postId": ObjectID,
	"userId": ObjectID,
	"answer": boolean,
}
```

### comments
```js
{
	"_id": ObjectID,
        "username": String,
	"createdAt": timestamp,
	"updatedAt": timestamp,
	"contents": String,
	"likes": Number,
	"postId": ObjectID,
	"userId": ObjectID,
}
```

### comment_likes
```js
{
	"id": commentId + userId,
	"commentId": ObjectID,
	"userId": ObjectID,
}
```

### post_statistics
```js
{
  postId: ObjectId,
    male: {
      10: {
        agrees: Number,
        disagrees: Number,
      },
      20: {
        agrees: Number,
        disagrees: Number,
      },
      30: {
        agrees: Number,
        disagrees: Number,
      },
      40: {
        agrees: Number,
        disagrees: Number,
      },
      50: {
        agrees: Number,
        disagrees: Number,
      },
      60: {
        agrees: Number,
        disagrees: Number,
      },
    female: {
      10: {
        agrees: Number,
        disagrees: Number,
      },
      20: {
        agrees: Number,
        disagrees: Number,
      },
      30: {
        agrees: Number,
        disagrees: Number,
      },
      40:{
        agrees: Number,
        disagrees: Number,
      },
      50:{
        agrees: Number,
        disagrees: Number,
      },
      60: {
        agrees: Number,
        disagrees: Number,
     },
    createdAt: timestamp
   },
 }
```