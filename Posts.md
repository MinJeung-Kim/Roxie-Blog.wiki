### `Post` Schema
```
{
  id: string; // 포스트 아이디
  title: string; // 포스트 제목
  description: string; // 포스트 설명
  category: string; // 포스트 카테고리
  content: string; // 포스트 내용
  image: string; // 포스트 이미지
  createdAt: Date; // 포스트 생성 날짜
  updatedAt: Date; // 포스트 수정 날짜
}
```

### `GET` /posts
- get all posts  

Response `200`
```
{
  [post, post, ...]
}
```

### `GET` /posts/:id
- get post by id  

Response `200`
```
{
  post
}
```

### `POST` /posts
- creating new post 

Request 
```
{
  id,
  title,
  description,
  category,
  content,
  image,
}
```

Response `201`
```
{
  post
}
```

### `PUT` /posts/:id
- updating post  

Request
```
{
  id,
  title,
  description,
  category,
  content,
  image,
}
```
Response `200`
```
{
  post
}
```
### `DELETE` /posts/:id
- deleting post 

Response `204` 