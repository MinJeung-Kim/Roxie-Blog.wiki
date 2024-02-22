# Posts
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
Response `200`
- get all posts
```
{
  [post, post, ...]
}
```

### `GET` /posts/:id
Response `200`
- get post by id
```
{
  post
}
```