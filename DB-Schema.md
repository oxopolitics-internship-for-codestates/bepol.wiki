# Database design
## Collections

### users
```js
{
	"_id": ObjectID,
	"username": string,
	"gender": string,
	"age": integer,
	"code": string,
}
```

### posts
```js
{
	"_id": ObjectID,
	"createdAt": timestamp,
	"title": string,
	"userId": ObjectID,
	"category": array,
	"purport": string,
	"contents": string,
	"attachments": [
            {
               fileName: string,
               savedFileName: string,
               path: string
            },
         ],
	"agrees": integer, 
	"disagrees": integer,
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
        "username": string,
	"createdAt": timestamp,
	"updatedAt": timestamp,
	"contents": string,
	"likes": integer,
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
	"id": commentId + userId,
	"male10": Integer,
	"male20": Integer,
        "male30": Integer,
        "male40": Integer,
        "male50": Integer,
        "male60": Integer,
        "female10": Integer,
	"female20": Integer,
        "female30": Integer,
        "female40": Integer,
        "female50": Integer,
        "female60": Integer,
}
```