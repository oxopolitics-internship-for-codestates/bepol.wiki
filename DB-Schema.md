# Database design
## Collections

### users
```js
{
	"_id": ObjectID,
	"username": string,
	"gender": string,
	"age": string,
	"code": string,
}
```

### posts
```js
{
	"_id": ObjectID,
	"createdAt": timestamp,
	"title": string,
	"user_id": ObjectID,
	"category": array,
	"purport": string,
	"contents": string,
	"attachments": array,
	"agrees": integer, 
	"disagrees": integer,
}
```

### post_answers
```js
{
	"id": post_id + user_id,
	"post_id": ObjectID,
	"user_id": ObjectID,
	"answer": boolean,
}
```

### comments
```js
{
	"_id": ObjectID,
	"createdAt": timestamp,
	"updatedAt": timestamp,
	"contents": ObjectID,
	"likes": integer,
	"post_id": ObjectID,
	"user_id": ObjectID,
}
```

### comment_likes
```js
{
	"id": comment_id + user_id,
	"comment_id": ObjectID,
	"user_id": ObjectID,
}
```